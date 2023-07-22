# terraformを使ってみた
## 実行コマンド
```sh
# 基本の流れ
terraform init
terraform plan
terraform apply
```

## GCEインスタンス作成画面からterraformコードを出力
```tf
# このコードは、Terraform 4.25.0、および 4.25.0 と後方互換性があるバージョンと互換性があります。# この Terraform コードの検証については、https://developer.hashicorp.com/terraform/tutorials/gcp-get-started/google-cloud-platform-build#format-and-validate-the-configuration をご覧ください

resource "google_compute_instance" "instance-1" {
  boot_disk {
    auto_delete = true
    device_name = "instance-1"

    initialize_params {
      image = "projects/cos-cloud/global/images/cos-stable-105-17412-101-51"
      size  = 10
      type  = "pd-balanced"
    }

    mode = "READ_WRITE"
  }

  can_ip_forward      = false
  deletion_protection = false
  enable_display      = false

  labels = {
    container-vm = "cos-stable-105-17412-101-51"
    goog-ec-src  = "vm_add-tf"
  }

  machine_type = "e2-micro"

  metadata = {
    gce-container-declaration = "spec:\n  containers:\n  - name: instance-1\n    image: asia-docker.pkg.dev/cloud-build-test/test-docker-repo/test:v2.60.3.1\n    securityContext:\n      privileged: true\n    stdin: false\n    tty: true\n  restartPolicy: Always\n# This container declaration format is not public API and may change without notice. Please\n# use gcloud command-line tool or Google Cloud Console to run Containers on Google Compute Engine."
  }

  name = "instance-1"

  network_interface {
    access_config {
      network_tier = "PREMIUM"
    }

    subnetwork = "projects/cloud-build-test230304/regions/asia-northeast2/subnetworks/default"
  }

  scheduling {
    automatic_restart   = true
    on_host_maintenance = "MIGRATE"
    preemptible         = false
    provisioning_model  = "STANDARD"
  }

  service_account {
    email  = "1000000000000-compute@developer.gserviceaccount.com"
    scopes = ["https://www.googleapis.com/auth/devstorage.read_only", "https://www.googleapis.com/auth/logging.write", "https://www.googleapis.com/auth/monitoring.write", "https://www.googleapis.com/auth/service.management.readonly", "https://www.googleapis.com/auth/servicecontrol", "https://www.googleapis.com/auth/trace.append"]
  }

  shielded_instance_config {
    enable_integrity_monitoring = true
    enable_secure_boot          = false
    enable_vtpm                 = true
  }

  tags = ["http-server", "https-server"]
  zone = "asia-northeast2-a"
}
```

## 参考リンク
- [tfstateにふれてみよう - Terraformのきほん](https://zenn.dev/sway/articles/terraform_biginner_tfstate)