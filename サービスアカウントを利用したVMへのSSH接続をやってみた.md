# サービスアカウントを利用したVMへのSSH接続
## 事前準備
- サービスアカウントの作成
    - コンソールにて作成
    - 以下の権限を付与
        - Compute OS ログイン
        - Compute インスタンス管理者（v1）
        - IAP で保護されたトンネル ユーザー
        - サービス アカウント ユーザー
- 接続先VMを作成
    - コンソールで入力した内容からterraformコードを生成  
    ※ 生成コードでは`preemptible`が`false`になっていてエラーになるので`true`に変更  
    　 SPOT-VMの場合は`preemptible`の値を`true`にする必要がある
      ```sh
      # このコードは、Terraform 4.25.0、および 4.25.0 と後方互換性があるバージョンと互換性があります。# この       Terraform コードの検証については、https://developer.hashicorp.com/terraform/tutorials/gcp-get-started/      google-cloud-platform-build#format-and-validate-the-configuration をご覧ください
      
      resource "google_compute_instance" "test-min-instance" {
        boot_disk {
          auto_delete = true
          device_name = "test-min-instance"
      
          initialize_params {
            image = "projects/debian-cloud/global/images/debian-11-bullseye-v20231010"
            size  = 10
            type  = "pd-balanced"
          }
      
          mode = "READ_WRITE"
        }
      
        can_ip_forward      = false
        deletion_protection = false
        enable_display      = false
      
        labels = {
          goog-ec-src = "vm_add-tf"
        }
      
        machine_type = "f1-micro"
        name         = "test-min-instance"
      
        network_interface {
          access_config {
            network_tier = "PREMIUM"
          }
      
          subnetwork = "projects/cloud-build-test230304/regions/asia-northeast2/subnetworks/default"
        }
      
        scheduling {
          automatic_restart   = false
          on_host_maintenance = "TERMINATE"
          preemptible         = true
          provisioning_model  = "SPOT"
        }
      
        service_account {
          email  = "1051575656871-compute@developer.gserviceaccount.com"
          scopes = ["https://www.googleapis.com/auth/cloud-platform"]
        }
      
        shielded_instance_config {
          enable_integrity_monitoring = true
          enable_secure_boot          = false
          enable_vtpm                 = true
        }
      
        zone = "asia-northeast2-a"
      }
      ```

## gcloudコマンドでVMにSSH接続を行う
- お試し環境は`gcr.io/cloud-builders/gcloud`を利用
    - インスタンス名にユーザ名を付与しないと接続できなかった
    - コマンドは以下
      ```sh
      ubuntu@DESKTOP-CFO5GRH:~$ docker run -ti --rm --entrypoint='' -v ./:/tmp/workspace gcr.io/    cloud-builders/  gcloud /bin/bash
      root@2b059615cc88:/tmp/workspace# gcloud auth activate-service-account --key-file=./key.json
      root@2b059615cc88:/tmp/workspace# gcloud compute ssh test-ssh@test-min-instance       --project=cloud-build-test230304 --zone=asia-northeast2-a --tunnel-through-iap
      ```
- 以下はサービスアカウントで代わりに接続するとのことでやってみた
    - サービスアカウントではなく、実行ユーザアカウントに`サービス アカウント トークン作成者`のロールが必要
    - コマンドは以下
      ```sh
      gcloud compute ssh test-min-instance \
          --impersonate-service-account=test-ssh-connect@cloud-build-test230304.iam.gserviceaccount.com
      ```

## お試しソース
```python
from google.cloud import oslogin_v1
from google.oauth2 import service_account
from typing import Optional

# from oauth2client.service_account import ServiceAccountCredentials

import requests
import subprocess
import time
import uuid


SERVICE_ACCOUNT_METADATA_URL = (
    "http://metadata.google.internal/computeMetadata/v1/instance/"
    "service-accounts/default/email"
)
HEADERS = {"Metadata-Flavor": "Google"}

SCOPES = ['https://www.googleapis.com/auth/cloud-platform']
SERVICE_ACCOUNT_KEY_FILE = './key.json'


def get_credential():
  """Creates a Credential object with the correct OAuth2 authorization.

  Uses the service account key stored in SERVICE_ACCOUNT_KEY_FILE.

  Returns:
    Credentials, the user's credential.
  """
#   credential = ServiceAccountCredentials.from_json_keyfile_name(
#     SERVICE_ACCOUNT_KEY_FILE, SCOPES)
  credential = service_account.Credentials.from_service_account_file(
    SERVICE_ACCOUNT_KEY_FILE, scopes=['https://www.googleapis.com/auth/cloud-platform', 'https://www.googleapis.com/auth/compute'])
  return credential

def execute(
    cmd: list[str],
    cwd: Optional[str] = None,
    capture_output: bool = False,
    env: Optional[dict] = None,
    raise_errors: bool = True,
) -> tuple[int, str]:
    """
    Run an external command (wrapper for Python subprocess).

    Args:
        cmd: The command to be run.
        cwd: Directory in which to run the command.
        capture_output: Should the command output be captured and returned or just ignored.
        env: Environmental variables passed to the child process.
        raise_errors: Should errors in run command raise exceptions.

    Returns:
        Return code and captured output.
    """
    print(f"Running command: {cmd}")
    process = subprocess.run(
        cmd,
        cwd=cwd,
        stdout=subprocess.PIPE if capture_output else subprocess.DEVNULL,
        stderr=subprocess.STDOUT,
        text=True,
        env=env,
        check=raise_errors,
    )
    output = process.stdout
    returncode = process.returncode

    if returncode:
        print(f"Command returned error status {returncode}")
        if capture_output:
            print(f"With output: {output}")

    return returncode, output

def create_ssh_key(
    oslogin_client: oslogin_v1.OsLoginServiceClient,
    account: str,
    expire_time: int = 300,
) -> str:
    """
    Generates a temporary SSH key pair and apply it to the specified account.

    Args:
        oslogin_client: OS Login client object.
        account: Name of the service account this key will be assigned to.
            This should be in form of `user/<service_account_username>`.
        expire_time: How many seconds from now should this key be valid.

    Returns:
        The path to private SSH key. Public key can be found by appending `.pub`
        to the file name.

    """
    private_key_file = f"/tmp/key-{uuid.uuid4()}"
    execute(["ssh-keygen", "-t", "rsa", "-N", "", "-f", private_key_file])

    with open(f"{private_key_file}.pub") as original:
        public_key = original.read().strip()

    # Expiration time is in microseconds.
    expiration = int((time.time() + expire_time) * 1000000)

    request = oslogin_v1.ImportSshPublicKeyRequest()
    request.parent = account
    request.ssh_public_key.key = public_key
    request.ssh_public_key.expiration_time_usec = expiration

    print(f"Setting key for {account}...")
    oslogin_client.import_ssh_public_key(request)

    # Let the key properly propagate
    time.sleep(5)

    return private_key_file

def run_ssh(cmd: str, private_key_file: str, username: str, hostname: str) -> str:
    """
    Runs a command on a remote system.

    Args:
        cmd: command to be run.
        private_key_file: private SSH key to be used for authentication.
        username: username to be used for authentication.
        hostname: hostname of the machine you want to run the command on.

    Returns:
        Output of the executed command.
    """
    ssh_command = [
        "ssh",
        "-i",
        private_key_file,
        "-o",
        "CheckHostIP=no",
        "-o",
        "HashKnownHosts=no",
        "-o",
        "HostKeyAlias=compute.2995624282046812193",
        "-o",
        "IdentitiesOnly=yes",
        "-o",
        "ProxyCommand /builder/google-cloud-sdk/platform/bundledpythonunix/bin/python3 /builder/google-cloud-sdk/lib/gcloud.py compute start-iap-tunnel test-min-instance %p --listen-on-stdin --project=cloud-build-test230304 --zone=asia-northeast2-a --verbosity=warning",
        "-o",
        "ProxyUseFdpass=no",
        "-o",
        "StrictHostKeyChecking=no",
        "-o",
        "UserKnownHostsFile=/dev/null",
        f"{username}@{hostname}",
        cmd,
    ]

    print(f"Running ssh command: {' '.join(ssh_command)}")
    tries = 0
    while tries < 3:
        try:
            ssh = subprocess.run(
                ssh_command,
                shell=False,
                stdout=subprocess.PIPE,
                stderr=subprocess.STDOUT,
                text=True,
                check=True,
                env={"SSH_AUTH_SOCK": ""},
                timeout=10,
            )
        except (subprocess.CalledProcessError, subprocess.TimeoutExpired) as err:
            time.sleep(10)
            tries += 1
            if tries == 3:
                if isinstance(err, subprocess.CalledProcessError):
                    print(
                        f"Failed to run SSH command (return code: {err.returncode}. Output received: {err.output}"
                    )
                else:
                    print("Failed to run SSH - timed out.")
                raise err
        else:
            return ssh.stdout

credentials = get_credential()
print(credentials)

client = oslogin_v1.OsLoginServiceClient(credentials=credentials)
print(client)

account = "users/test-ssh-connect@cloud-build-test230304.iam.gserviceaccount.com" 
# request = oslogin_v1.GetLoginProfileRequest(
#     name=account,
# )
# response = client.get_login_profile(request=request)
# print(response)

# client.from_service_account_json(key_path)

private_key_file = create_ssh_key(client, account)

try:
    # Using the OS Login API, get the POSIX username from the login profile
    # for the service account.
    profile = client.get_login_profile(name=account)
    username = profile.posix_accounts[0].username
    # Create the hostname of the target instance using the instance name,
    # the zone where the instance is located, and the project that owns the
    # instance.
    hostname = "compute.2995624282046812193"
    # Run a command on the remote instance over SSH.
    result = run_ssh("hostname -i", private_key_file, username, hostname)
    # Print the command line output from the remote instance.
    print(result)
finally:
    # Shred the private key and delete the pair.
    execute(["shred", private_key_file])
    execute(["rm", private_key_file])
    execute(["rm", f"{private_key_file}.pub"])
```

## 参考リンク
- VMの作成
    - [※ Spot VM を作成して使用する](https://cloud.google.com/compute/docs/instances/create-use-spot?hl=ja#terraform)
- サービスアカウントを利用してgcloudコマンドでVMにSSH接続を行う
    - [※ gcloud auth activate-service-account](https://cloud.google.com/sdk/gcloud/reference/auth/activate-service-account)
    - [※ SSH 接続のトンネリング(IAPを利用した接続)](https://cloud.google.com/iap/docs/using-tcp-forwarding?hl=ja#tunneling_ssh_connections)
    - [gcloud compute ssh](https://cloud.google.com/sdk/gcloud/reference/compute/ssh#--internal-ip)
    - [※ gcloud compute ssh でサーバに接続できなくなった（Permission denied (publickey,gssapi-keyex,gssapi-with-mic)）原因と解決策](https://qiita.com/toralab_mitsui/items/1d70368285248073d085)
    - [SSH エラーのトラブルシューティング](https://cloud.google.com/compute/docs/troubleshooting/troubleshooting-ssh-errors?hl=ja)
    - [サービス アカウントを使用して接続する](https://cloud.google.com/compute/docs/connect/set-up-service-account-ssh?hl=ja)
    - [サービス アカウントの権限借用の管理](https://cloud.google.com/iam/docs/impersonating-service-accounts?hl=ja)
- pythonでサービスアカウントを利用してSSH接続を行う
    - [※ SSH を使用するようにアプリを構成する](https://cloud.google.com/compute/docs/tutorials/service-account-ssh?hl=ja)
    - [※ Package os_login_service](https://cloud.google.com/python/docs/reference/oslogin/latest/google.cloud.oslogin_v1.services.os_login_service)
    - [googleapis/python-api-core](https://github.com/googleapis/python-api-core)
    - [googleapis/python-oslogin](https://github.com/googleapis/python-oslogin)
    - クライアント生成時にサービスアカウントを渡すために確認した参考リンク
        - [Python Client for Google Cloud Storage](https://cloud.google.com/python/docs/reference/storage/latest)
        - [Google user account impersonates as Service Account vs using Google Groups](https://hilliao.medium.com/google-cloud-identity-impersonates-as-service-account-vs-using-google-groups-3bdf668cdc9f)
        - [サービス アカウント キー ファイルを使用してクライアントを作成する](https://cloud.google.com/bigquery/docs/samples/bigquery-client-json-credentials?hl=ja#bigquery_client_json_credentials-python)
        - [サーバー間アプリケーションに OAuth 2.0 を使用する](https://developers.google.com/identity/protocols/oauth2/service-account?hl=ja#python)
        - [※ google.oauth2.service_account module](https://google-auth.readthedocs.io/en/master/reference/google.oauth2.service_account.html)
        - [サービス アカウントを使用するユーザー向けの Python クイックスタート](https://developers.google.com/zero-touch/guides/customer/quickstart/python-service-account?hl=ja)
        - [※ google-api-python-client/docs/oauth.md](https://github.com/googleapis/google-api-python-client/blob/f90d7f58bd6d2b8d31051e95b6c9900223346a9c/docs/oauth.md?plain=1#L101)
        - [※ Authentication](https://googleapis.dev/python/google-api-core/latest/auth.html)
    - サービスアカウントのクレデンシャル取得時に指定するスコープについて
        - [サービス アカウント](https://cloud.google.com/compute/docs/access/service-accounts?hl=ja)
        - [※ Google API の OAuth 2.0 スコープ](https://developers.google.com/identity/protocols/oauth2/scopes?hl=ja)
    - Cloud Functionsで利用できるコマンドなどの確認
        - [Python での依存関係を指定する](https://cloud.google.com/functions/docs/writing/specifying-dependencies-python?hl=ja)
- pythonコーディング関連
    - [【python3】戻り値を複数返す・受け取る](https://note.com/yucco72/n/n81d27e7dac4f)
- `apt-get upgrade`でのエラー
    - [Ubuntu20.10 「^Citing for cache lock: Could not get lock /var/lib/dpkg/lock-frontend」発生時の対処法](https://mebee.info/2021/05/26/post-34983/)
    - [kill -9 強制終了オプション つける意味](https://it-afi.com/linux/kill-9-%E5%BC%B7%E5%88%B6%E7%B5%82%E4%BA%86%E3%82%AA%E3%83%97%E3%82%B7%E3%83%A7%E3%83%B3-%E3%81%A4%E3%81%91%E3%82%8B%E6%84%8F%E5%91%B3/)
- 