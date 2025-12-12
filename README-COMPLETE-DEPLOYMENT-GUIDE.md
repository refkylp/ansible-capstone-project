# Phonebook Blue-Green Deployment - Kurulum Rehberi

Bu rehber, hiç bilmeyen birinin bile sıfırdan başlayıp Phonebook uygulamasını Blue-Green deployment stratejisiyle AWS'de çalıştırabilmesini sağlar.

---

## İçindekiler

1. [Proje Hakkında](#proje-hakkında)
2. [Gereksinimler](#gereksinimler)
3. [Mimari Yapı](#mimari-yapı)
4. [Adım 1: Projeyi Fork Et ve İndir](#adım-1-projeyi-fork-et-ve-i̇ndir)
5. [Adım 2: AWS Hazırlığı](#adım-2-aws-hazırlığı)
6. [Adım 3: Terraform ile AWS Altyapısı](#adım-3-terraform-ile-aws-altyapısı)
7. [Adım 4: Control Node'a Bağlan](#adım-4-control-nodea-bağlan)
8. [Adım 5: Control Node'da Projeyi Hazırla](#adım-5-control-nodeda-projeyi-hazırla)
9. [Adım 6: Ansible Yapılandırması](#adım-6-ansible-yapılandırması)
10. [Adım 7: Ansible Vault Setup](#adım-7-ansible-vault-setup)
11. [Adım 8: İlk Deployment](#adım-8-i̇lk-deployment)
12. [Adım 9: Blue-Green Switch Test](#adım-9-blue-green-switch-test)
13. [Adım 10: Rollback Test](#adım-10-rollback-test)
14. [Troubleshooting](#troubleshooting)
15. [Sonraki Adımlar](#sonraki-adımlar)

---

## Proje Hakkında

### Ne Yapıyoruz?

**Phonebook** adında basit bir Flask web uygulamasını AWS'de **Blue-Green deployment** stratejisiyle çalıştırıyoruz.

### Blue-Green Deployment Nedir?

- **Blue:** Şu anda çalışan, kullanıcıların gördüğü versiyon
- **Green:** Yeni versiyon, test ediliyor
- **Switch:** Green test edilip hazır olduğunda, trafiği Green'e yönlendiriyoruz
- **Rollback:** Green'de sorun çıkarsa, anında Blue'ya geri dönüyoruz

### Neden Blue-Green?

- **Sıfır kesinti** - Kullanıcılar hiçbir şey fark etmez
- **Güvenli güncelleme** - Önce test, sonra production
- **Hızlı rollback** - Sorun olursa 1 saniyede geri dön
- **A/B testing** - İki versiyonu karşılaştırabilirsiniz

---

## Gereksinimler

### AWS Account

- AWS hesabı (Free tier yeterli)
- IAM kullanıcısı veya Admin yetkisi
- AWS CLI kurulu ve yapılandırılmış (lokal makinede)
- AWS credentials yapılandırılmış

### Lokal Makine

**İşletim Sistemi:**
- Windows, Linux veya macOS (herhangi biri uygun)

**Yazılımlar:**
- Terraform 1.0+ kurulu
- Git kurulu
- SSH client (ssh komutu)
- Text editor (VS Code önerilir)
- GitHub hesabı

**NOT:** Ansible'ı lokal makinenize kurmanıza gerek yok! Terraform otomatik olarak bir Control Node (EC2 instance) oluşturacak ve üzerine Ansible kuracak.

### Bilgi Seviyesi

- Temel Linux komutları
- YAML syntax (öğrenerek ilerleyebilirsiniz)
- Temel AWS bilgisi (EC2, Security Groups)
- Temel Git bilgisi (clone, commit, push)

**ÖNEMLI:** Bu rehber baştan sona her şeyi açıkladığı için önceden bilmek zorunda değilsiniz!

---

## Mimari Yapı

```
        Lokal Makine
            │ (Terraform çalıştır)
            ▼
┌───────────────────────────────────────────────────────────────┐
│                      AWS CLOUD                                │
│                                                               │
│  ┌─────────────────┐                                         │
│  │  Control Node   │ ◄─── SSH ile bağlan, Ansible komutları  │
│  │  (EC2 Ubuntu)   │      buradan çalıştır                   │
│  │  Ansible yüklü  │                                         │
│  └────────┬────────┘                                         │
│           │ (Ansible ile yönet)                              │
│           ▼                                                  │
│  ┌───────────────────────────────────────────────┐          │
│  │    Application Load Balancer                  │          │
│  │    (Traffic Yönlendiricisi)                   │          │
│  └──────────┬───────────────────┬─────────────────┘          │
│             │                   │                            │
│   ┌─────────▼─────────┐  ┌─────▼──────────┐                │
│   │   Blue Server     │  │  Green Server  │                │
│   │  (Production)     │  │   (Staging)    │                │
│   │  Flask App        │  │  Flask App     │                │
│   └─────────┬─────────┘  └────────┬───────┘                │
│             │                      │                         │
│             └──────────┬───────────┘                         │
│                        │                                     │
│              ┌─────────▼──────────┐                         │
│              │  MySQL Database    │                         │
│              │  (phonebook_db)    │                         │
│              └────────────────────┘                         │
└───────────────────────────────────────────────────────────────┘
```

**4 EC2 Instance (Tamamı Ubuntu 22.04):**
1. **Control Node** - Ansible kurulu, buradan tüm deployment komutları çalıştırılır
2. **db_server_phonebook** - MySQL veritabanı
3. **blue_server_phonebook** - Blue environment (production)
4. **green_server_phonebook** - Green environment (staging)

**1 ALB (Application Load Balancer):**
- Trafiği blue veya green'e yönlendirir
- Health check yapar
- Switch sırasında kesintisiz geçiş sağlar

**İş Akışı:**
1. Lokal makineden GitHub'dan projeyi fork edip clone ediyoruz
2. Lokal makineden Terraform ile 4 EC2 instance oluşturuyoruz
3. Control Node'a SSH ile bağlanıyoruz
4. Control Node'da GitHub'dan projeyi clone ediyoruz
5. Tüm Ansible komutları Control Node üzerinden çalıştırılır
6. Control Node, diğer 3 sunucuyu (DB, Blue, Green) yönetir

---

## Adım 1: Projeyi Fork Et ve İndir

**Bu adımda ne yapacağız:**
GitHub'daki hazır projeyi kendi hesabınıza fork edecek (kopyalayacak) ve lokal makinenize indireceksiniz.

**Neden önemli:**
Projenin tüm dosyaları (Terraform, Ansible, deployment guide) hazır. Fork ederek kendi kopyanızı oluşturuyorsunuz. Böylece değişiklik yapabilir ve kendi versiyonunuzu yönetebilirsiniz.

### 1.1: GitHub Hesabı Oluştur (Eğer yoksa)

1. Tarayıcınızda [github.com](https://github.com) adresine gidin
2. "Sign up" butonuna tıklayın
3. Email, kullanıcı adı ve şifre belirleyin
4. Email adresinizi doğrulayın

### 1.2: Projeyi Fork Et

1. Tarayıcınızda şu adrese gidin:
   ```
   https://github.com/refkylp/ansible-capstone-project
   ```

2. Sağ üst köşedeki **"Fork"** butonuna tıklayın

3. Açılan sayfada:
   - **Owner:** Kendi GitHub kullanıcı adınız olacak (otomatik seçilir)
   - **Repository name:** `ansible-capstone-project` (değiştirmeyin)
   - **Description:** (isteğe bağlı)
   - **Copy the main branch only:** İşaretli olsun

4. **"Create fork"** butonuna tıklayın

5. Birkaç saniye içinde projenin kopyası kendi hesabınızda oluşacak
   - URL: `https://github.com/YOUR_USERNAME/ansible-capstone-project`

**Açıklama:** Fork, başkasının projesini kendi hesabınıza kopyalamaktır. Artık bu projenin sahibi sizsiniz ve istediğiniz değişikliği yapabilirsiniz.

### 1.3: Projeyi Lokal Makinenize İndirin

```bash
# Lokal makinenizde, uygun bir klasöre gidin (örneğin Home veya Documents)
cd ~

# Projeyi clone edin (YOUR_USERNAME yerine kendi GitHub kullanıcı adınızı yazın)
git clone https://github.com/YOUR_USERNAME/ansible-capstone-project.git

# Klasöre girin
cd ansible-capstone-project

# İçeriği kontrol edin
ls -la
```

**Görmelisiniz:**
```
.
├── README-COMPLETE-DEPLOYMENT-GUIDE.md  # Bu dosya
├── terraform-files/                     # Terraform dosyaları
│   ├── main.tf
│   ├── variable.tf
│   ├── myvars.auto.tfvars
│   └── ansible.cfg
└── ansible-project/                     # Ansible dosyaları
    ├── playbook.yml
    ├── roles/
    ├── inventory_aws_ec2.yml
    ├── group_vars/
    ├── host_vars/
    ├── phonebook/
    └── *.sh
```

**Açıklama:** Projenin tüm dosyaları artık lokal makinenizde. Terraform ile altyapıyı oluşturacak, sonra Ansible ile deployment yapacağız.

---

## Adım 2: AWS Hazırlığı

**Bu adımda ne yapacağız:**
AWS'de çalışma ortamını hazırlamak için gerekli yapılandırmaları yapacağız. AWS CLI'ı kuracak ve SSH key hazırlayacağız.

**Neden önemli:**
Terraform'un AWS'de kaynak oluşturabilmesi için AWS credentials'a ihtiyacı var. SSH key ise EC2 instance'lara bağlanmak için gerekli.

### 2.1: AWS CLI Kurulumu ve Yapılandırma

```bash
# AWS CLI versiyonunu kontrol et
aws --version
# aws-cli/2.x.x ... görmelisiniz

# Eğer kurulu değilse:
# Ubuntu/Debian:
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# macOS (Homebrew):
brew install awscli

# Windows: https://aws.amazon.com/cli/ adresinden indirin
```

**AWS Credentials Yapılandırma:**

```bash
aws configure
```

**Soruları Yanıtlayın:**
```
AWS Access Key ID: [AWS Console'dan aldığınız key]
AWS Secret Access Key: [AWS Console'dan aldığınız secret]
Default region name: us-east-1
Default output format: json
```

**Test:**
```bash
aws sts get-caller-identity
# Account ID ve User ARN görmelisiniz
```

**Açıklama:** Terraform ve Ansible, AWS'ye bu credentials ile bağlanacak.

### 2.2: SSH Key Pair Oluştur veya Hazırla

AWS'de bir key pair oluşturup, lokal makinenize indirin.

**Seçenek 1: AWS Console'dan Key Pair Oluştur**

1. AWS Console → EC2 → Key Pairs
2. "Create key pair" butonuna tıklayın
3. Name: `YourName-KeyPair`
4. Key pair type: RSA
5. Private key file format: .pem
6. "Create key pair" - Dosya otomatik indirilir
7. İndirilen `.pem` dosyasını projenizin `terraform-files/` klasörüne taşıyın

**Seçenek 2: Varolan Key'i Kullan**

Eğer zaten bir key pair'iniz varsa, `.pem` dosyasını `terraform-files/` klasörüne kopyalayın.

**Key Permission Ayarla:**

```bash
# Proje dizinine gidin
cd ~/ansible-capstone-project/terraform-files

# Key'e doğru permission verin (ZORUNLU!)
chmod 400 YourName-KeyPair.pem

# Kontrol edin
ls -la *.pem
# -r-------- görmelisiniz
```

**Açıklama:** SSH key olmadan EC2 instance'lara bağlanamazsınız. Permission 400 olmazsa SSH bağlantı hatası alırsınız.

---

## Adım 3: Terraform ile AWS Altyapısı

**Bu adımda ne yapacağız:**
Terraform kullanarak AWS üzerinde 4 EC2 instance, Application Load Balancer, Security Groups ve IAM roller oluşturacağız. Tüm altyapı otomatik olarak kurulacak.

**Neden önemli:**
Manuel olarak AWS Console'dan tek tek kaynak oluşturmak yerine, kod ile otomatize ediyoruz. Bu sayede her seferinde aynı ortamı oluşturabilir ve hata payını azaltırız.

### 3.1: Terraform Variables Ayarla

```bash
# terraform-files klasörüne gidin
cd ~/ansible-capstone-project/terraform-files

# myvars.auto.tfvars dosyasını düzenleyin
nano myvars.auto.tfvars
```

**Aşağıdaki değerleri kendi bilgilerinizle değiştirin:**

```hcl
aws_region = "us-east-1"
mykey      = "YourName-KeyPair"        # Key pair adı (.pem uzantısı OLMADAN)
mykeypem   = "YourName-KeyPair.pem"    # .pem dosya adı
user       = "yourname"                # Kendi adınız (küçük harf)
```

**Kaydet:** `Ctrl+O`, Enter, `Ctrl+X`

**Açıklama:** Bu değişkenler Terraform'a hangi region, hangi key kullanacağını söyler.

### 3.2: Terraform Init (İlk Kurulum)

```bash
# terraform-files klasöründe olduğunuzdan emin olun
terraform init
```

**Beklenen Çıktı:**
```
Initializing the backend...
Initializing provider plugins...
- Installing hashicorp/aws v5.x.x...

Terraform has been successfully initialized!
```

**Açıklama:** Terraform, AWS ile konuşmak için gerekli pluginleri indirir.

### 3.3: Terraform Plan (Ne Yapılacak?)

```bash
terraform plan
```

**Beklenen Çıktı Özeti:**
```
Plan: 15 to add, 0 to change, 0 to destroy.
```

**İncelenmesi Gerekenler:**
- `+ aws_instance.nodes[0]` - Control Node (Ansible installed)
- `+ aws_instance.nodes[1]` - Database server
- `+ aws_instance.nodes[2]` - Blue server
- `+ aws_instance.nodes[3]` - Green server
- `+ aws_lb.app_lb` - Load balancer
- `+ aws_security_group...` - Güvenlik grupları
- `+ null_resource.config` - Control Node provisioning

**Açıklama:** Yanlışlıkla yanlış kaynak oluşturmamak için önce plan'ı görüyoruz.

### 3.4: Terraform Apply (Altyapıyı Oluştur)

```bash
terraform apply
```

**Onay İste:**
```
Do you want to perform these actions?
  Enter a value: yes  # "yes" yaz ve Enter
```

**Ne Olur:**
- 4 EC2 instance başlatılır (~2-3 dakika)
- Control Node'a Ansible kurulumu yapılır (~2 dakika)
- ALB oluşturulur (~3 dakika)
- Security groups ayarlanır
- IAM roles attach edilir
- Control Node'a SSH key kopyalanır

**BEKLEME SÜRESİ: 5-7 dakika**

**Beklenen Çıktı (Son):**
```
Apply complete! Resources: 15 added, 0 changed, 0 destroyed.

Outputs:

control_node_ip = "18.234.56.78"
db_server_ip = "44.222.85.252"
blue_server_ip = "98.84.23.39"
green_server_ip = "34.229.64.209"
alb_listener_arn = "arn:aws:elasticloadbalancing:us-east-1:..."
phonebook_tg_blue_arn = "arn:aws:elasticloadbalancing:us-east-1:..."
phonebook_tg_green_arn = "arn:aws:elasticloadbalancing:us-east-1:..."
```

**ÖNEMLI:**
- `control_node_ip`'yi not edin! Bu sunucuya SSH ile bağlanacaksınız.
- Tüm ARN'leri not edin, Ansible playbook'larında kullanacaksınız.

**Açıklama:** Altyapıyı AWS'de fiziksel olarak oluşturuyoruz. Artık 4 EC2 çalışıyor ve Control Node Ansible'a hazır!

---

## Adım 4: Control Node'a Bağlan

**Bu adımda ne yapacağız:**
Terraform'un oluşturduğu Control Node'a (EC2) SSH ile bağlanacağız. Bu sunucu üzerinden tüm Ansible komutlarını çalıştıracağız.

**Neden önemli:**
Control Node, deployment işlemlerinin merkezi. Ansible buradan çalıştırılacak, diğer sunucular buradan yönetilecek.

### 4.1: VS Code Remote SSH ile Bağlan (Önerilen)

**Avantajları:**
- Dosya yapısını görsel olarak görme
- Syntax highlighting ile düzenleme
- Dosyalarda arama yapma (Ctrl+Shift+F)
- Multiple terminal açma
- YAML, Python için extension desteği

**Adım 1: Remote SSH Extension Kur**

1. VS Code'u açın
2. Extensions (Ctrl+Shift+X)
3. "Remote - SSH" ara ve kur
4. VS Code'u yeniden başlatın

**Adım 2: SSH Config Dosyasını Düzenle**

```bash
# Lokal makinenizde
# Windows: C:\Users\YourUsername\.ssh\config
# Linux/Mac: ~/.ssh/config

# Config dosyasını açın (yoksa oluşturun)
code ~/.ssh/config

# veya Windows'ta:
notepad C:\Users\YourUsername\.ssh\config
```

**Aşağıdakileri ekleyin:**
```
Host ansible-control
    HostName <CONTROL_NODE_IP>
    User ubuntu
    IdentityFile C:\path\to\ansible-capstone-project\terraform-files\YourName-KeyPair.pem
    StrictHostKeyChecking no
```

**ÖNEMLI:**
- `<CONTROL_NODE_IP>` yerine Terraform output'tan aldığınız IP'yi yazın
- `IdentityFile` yolunu kendi `.pem` dosyanızın tam yoluna göre düzenleyin
- Windows'ta path ters slash `\` kullanır: `C:\Users\...`
- Linux/Mac'te path düz slash `/` kullanır: `/home/user/...`

**Adım 3: VS Code'dan Bağlan**

1. VS Code'da `Ctrl+Shift+P` basın
2. "Remote-SSH: Connect to Host" yazın ve seçin
3. "ansible-control" seçin
4. Yeni VS Code penceresi açılacak
5. "Linux" seçin (ilk bağlantıda sorar)
6. Bağlantı kurulacak

**Adım 4: Klasör Aç**

VS Code'da (Control Node'a bağlıyken):
```
File → Open Folder → /home/ubuntu/
```

### 4.2: Klasik SSH (Alternatif)

```bash
# Lokal makinenizden terminal ile bağlanın
cd ~/ansible-capstone-project/terraform-files

ssh -i YourName-KeyPair.pem ubuntu@<CONTROL_NODE_IP>

# Bağlandığınızda:
ubuntu@Control-Node:~$
```

**Sorun Çıkarsa:**
```bash
# Permission hatası (lokal makinede):
chmod 400 YourName-KeyPair.pem

# Connection timeout:
# AWS Console → EC2 → Security Groups
# Port 22 açık mı kontrol edin
```

### 4.3: Kurulumları Kontrol Et

```bash
# Control Node'da (VS Code terminal veya SSH)
ansible --version
# ansible [core 2.15.x] görmeli

aws --version
# aws-cli/2.x.x görmeli

ls -la ~/*.pem
# SSH key kopyalanmış olmalı
```

**NOT:** Kurulumlar eksikse, Terraform'un `null_resource.config` kısmı çalışmamış demektir.

**Çözüm:**
```bash
# Lokal makinenizde (terraform-files klasöründe)
terraform taint null_resource.config
terraform apply --auto-approve
```

---

## Adım 5: Control Node'da Projeyi Hazırla

**Bu adımda ne yapacağız:**
Control Node'da GitHub'dan fork ettiğiniz projeyi clone edecek ve Ansible için gerekli dosyaları hazırlayacaksınız.

**Neden önemli:**
Ansible playbook'ları ve role'ler Control Node'da olmalı. Tüm deployment komutları buradan çalıştırılacak.

### 5.1: Projeyi Clone Et ve Ansible Klasörünü Hazırla

```bash
# Control Node'da (VS Code terminal veya SSH)
cd /home/ubuntu

# GitHub'dan tüm projeyi clone edin (YOUR_USERNAME yerine kendi kullanıcı adınızı yazın)
git clone https://github.com/YOUR_USERNAME/ansible-capstone-project.git

# Sadece ansible-project klasörünü /home/ubuntu/ altına taşıyın
mv ansible-capstone-project/ansible-project /home/ubuntu/

# Gereksiz dosyaları temizleyin (terraform-files lokal makinede zaten var)
rm -rf ansible-capstone-project

# Çalışma dizinine gidin
cd /home/ubuntu/ansible-project

# İçeriği kontrol edin
ls -la
```

**Görmelisiniz:**
```
.
├── playbook.yml
├── roles/
├── inventory_aws_ec2.yml
├── group_vars/
├── host_vars/
├── phonebook/
├── get-vault-password.sh
└── ansible.cfg
```

**Açıklama:** Artık sadece Ansible dosyaları Control Node'da (`/home/ubuntu/ansible-project/`). Terraform dosyaları lokal makinenizde zaten var ve kullanıldı, Control Node'da gereksiz.

---

## Adım 6: Ansible Yapılandırması

**Bu adımda ne yapacağız:**
Ansible'ın AWS ile çalışması için gerekli paketleri kuracak ve dynamic inventory'yi yapılandıracağız.

**Neden önemli:**
Ansible'ın AWS API'leri ile konuşabilmesi, EC2 instance'ları otomatik bulabilmesi için bu paketler şart.

### 6.1: AWS Ansible Collection Kur

```bash
# Control Node'da - ansible-project klasöründe
cd /home/ubuntu/ansible-project

# AWS modüllerini kur
ansible-galaxy collection install amazon.aws community.general

# Kontrol et
ansible-galaxy collection list | grep -E "amazon.aws|community.general"
```

**Beklenen Çıktı:**
```
amazon.aws            8.x.x
community.general     9.x.x
```

**Açıklama:** Ansible'ın AWS ile (ALB, EC2) çalışması için bu koleksiyonlar gerekli.

### 6.2: Python Boto3 Kur

```bash
# Control Node'da - pip3 kur
export DEBIAN_FRONTEND=noninteractive
sudo apt install python3-pip -y

# AWS SDK kur
pip3 install boto3 botocore

# Kontrol et
python3 -c "import boto3; print(boto3.__version__)"
```

**Beklenen Çıktı:** `1.42.x` veya üzeri

**Açıklama:** Ansible'ın AWS API'lerini kullanabilmesi için boto3 gerekli.

### 6.3: Dynamic Inventory Yapılandır

**ÖNEMLI:** Bu projede **AWS EC2 Dynamic Inventory** kullanıyoruz.

```bash
# inventory_aws_ec2.yml dosyasını kontrol edin
cat inventory_aws_ec2.yml
```

**SSH Key Path'i Güncelleyin:**

```bash
nano inventory_aws_ec2.yml
```

**Bu satırı bulun ve key isminizi yazın:**
```yaml
ansible_ssh_private_key_file: "'~/YourName-KeyPair.pem'"
```

**Kaydet:** `Ctrl+O`, Enter, `Ctrl+X`

**Dynamic Inventory Test:**

```bash
# Tüm host'ları listele
ansible-inventory -i inventory_aws_ec2.yml --graph

# Sunuculara ping at
ansible all -i inventory_aws_ec2.yml -m ping
```

**Başarılı Çıktı:**
```
db_server_phonebook | SUCCESS => { "ping": "pong" }
blue_server_phonebook | SUCCESS => { "ping": "pong" }
green_server_phonebook | SUCCESS => { "ping": "pong" }
```

**Hata Alırsanız:**
```bash
# SSH key permission kontrolü
ls -la ~/YourName-KeyPair.pem
# -r-------- 1 ubuntu ubuntu görmeli (400 permission)

# Gerekirse düzelt
chmod 400 ~/YourName-KeyPair.pem

# IAM role kontrolü
aws sts get-caller-identity
```

**Açıklama:** Dynamic inventory, AWS'den instance'ları otomatik çeker. Tag-based gruplama sayesinde sunucuları kolayca yönetiriz.

### 6.4: Ansible.cfg Yapılandır

```bash
# ansible.cfg dosyasını düzenle
nano ansible.cfg
```

**Aşağıdaki içeriği ekleyin/güncelleyin:**

```ini
[defaults]
inventory = /home/ubuntu/ansible-project/inventory_aws_ec2.yml
host_key_checking = False
remote_user = ubuntu
roles_path = /home/ubuntu/ansible-project/roles
deprecation_warnings = False
interpreter_python = auto_silent
vault_password_file = /home/ubuntu/ansible-project/get-vault-password.sh
```

**Kaydet:** `Ctrl+O`, Enter, `Ctrl+X`

**Test:**
```bash
# Artık -i parametresi olmadan çalışır
ansible all -m ping
```

**Açıklama:** ansible.cfg sayesinde her komutta `-i inventory_aws_ec2.yml` yazmaya gerek kalmaz.

---

## Adım 7: Ansible Vault Setup

**Bu adımda ne yapacağız:**
Hassas bilgileri (veritabanı şifreleri, API token'ları) güvenli şekilde saklamak için Ansible Vault ve AWS Systems Manager Parameter Store kullanacağız.

**Neden önemli:**
Şifreleri ve gizli bilgileri açık metin olarak dosyalarda tutmak güvenlik riski oluşturur. Ansible Vault ile şifreleyip, AWS Parameter Store'da saklayarak güvenli bir yöntem kullanıyoruz.

### 7.1: Parameter Store'a Vault Şifresi Ekle

AWS Systems Manager konsoluna gidin:

**Adımlar:**
1. AWS Console → Systems Manager
2. Sol menüden "Parameter Store" seçin
3. "Create parameter" butonuna tıklayın
4. Bilgileri girin:
   ```
   Name: /ansible/phonebook/vault-password
   Type: SecureString
   Value: vault123
   ```
5. "Create parameter" butonuna tıklayın

### 7.2: Script'e Execute Permission Ver

```bash
# Control Node'da - ansible-project klasöründe
cd /home/ubuntu/ansible-project

chmod +x get-vault-password.sh

# Kontrol et
ls -la get-vault-password.sh
# -rwxr-xr-x görmelisiniz
```

### 7.3: Vault Dosyasını Encrypt Et

```bash
# Vault dosyasını şifrele
ansible-vault encrypt group_vars/all/vault.yml
```

**Vault şifresi soracak:** `vault123` (Parameter Store'a kaydettiğiniz şifre)

**Beklenen Çıktı:**
```
Encryption successful
```

**Test:**
```bash
# Şifreli dosyayı görüntüle
cat group_vars/all/vault.yml
# $ANSIBLE_VAULT;1.1;AES256 ile başlayan şifreli metin görmelisiniz

# Decrypt test
ansible-vault view group_vars/all/vault.yml
# Şifrelenmemiş içeriği göreceksiniz
```

**Açıklama:** Hassas bilgiler şifrelenmiş. Ansible, `get-vault-password.sh` script'i sayesinde AWS Parameter Store'dan şifreyi otomatik alıp decrypt edecek.

---

## Adım 8: İlk Deployment

**Bu adımda ne yapacağız:**
Veritabanını, Blue server'ı ve Green server'ı Ansible ile deploy edeceğiz. Her adımda test ederek ilerleyeceğiz.

**Neden önemli:**
Tüm deployment'ı bir anda yapmak yerine, adım adım ilerleyerek her katmanı test ediyoruz. Sorun olursa hangi aşamada olduğunu hemen anlayabiliriz.

**HATIRLATMA:** Tüm bu adımlar Control Node üzerinde çalıştırılacak!

### 8.1: Pre-Flight Check

```bash
# Control Node'da
cd /home/ubuntu/ansible-project

# Dosyaları kontrol et
ls -la

# Ansible ping test
ansible all -m ping
# Tüm sunucular "pong" dönmeli
```

### 8.2: Database Deploy Et

```bash
ansible-playbook playbook.yml --tags db
```

**Süre:** 3-5 dakika

**Başarılı Çıktı:**
```
PLAY RECAP *********************************************************************
db_server_phonebook        : ok=21   changed=8    unreachable=0    failed=0
```

**Database Test:**
```bash
# DB server'ın private IP'sini alın
ansible-inventory --graph | grep db_server

# DB server'a bağlanın (private IP kullanın)
ssh -i ~/YourName-KeyPair.pem ubuntu@<DB_PRIVATE_IP>

# MySQL'e giriş
mysql -u remoteUser -pcloud123

# Database kontrol
SHOW DATABASES;
USE phonebook_db;
SHOW TABLES;

# Çıkış
exit
exit
```

### 8.3: Blue Server Deploy Et

```bash
# Control Node'da
cd /home/ubuntu/ansible-project

ansible-playbook playbook.yml --tags blue
```

**Süre:** 2-3 dakika

**Başarılı Çıktı:**
```
PLAY RECAP *********************************************************************
blue_server_phonebook      : ok=18   changed=12   unreachable=0    failed=0
```

**Blue Server Test:**
```bash
# Blue server'ın public IP'sini Terraform output'tan alın
# Lokal makinenizde veya browser'da:
curl http://<BLUE_PUBLIC_IP>/health

# Browser'da açın:
# http://<BLUE_PUBLIC_IP>/
# "Blue" yazısını görmelisiniz
```

### 8.4: Green Server Deploy Et

```bash
# Control Node'da
ansible-playbook playbook.yml --tags green
```

**Süre:** 2-3 dakika

**Başarılı Çıktı:**
```
PLAY RECAP *********************************************************************
green_server_phonebook     : ok=18   changed=12   unreachable=0    failed=0
```

**Green Server Test:**
```bash
# Green server'ın public IP'sini Terraform output'tan alın
curl http://<GREEN_PUBLIC_IP>/health

# Browser'da açın:
# http://<GREEN_PUBLIC_IP>/
# "Green" yazısını görmelisiniz
```

### 8.5: ALB (Load Balancer) Kontrol

```bash
# Control Node'da - ALB DNS adını alın
aws elbv2 describe-load-balancers \
  --names phonebook-alb \
  --query 'LoadBalancers[0].DNSName' \
  --output text
```

**Beklenen Çıktı:**
```
phonebook-alb-1234567890.us-east-1.elb.amazonaws.com
```

**Browser'da açın:**
```
http://phonebook-alb-1234567890.us-east-1.elb.amazonaws.com/
```

**Şu anda:** Blue server görünmeli (ALB default olarak blue'ya yönlendirir)

**Açıklama:** Kullanıcılar bu ALB DNS'i üzerinden uygulamaya erişecek. Blue/Green switch burada yapılıyor.

---

## Adım 9: Blue-Green Switch Test

**Bu adımda ne yapacağız:**
Production trafiğini Blue environment'tan Green environment'a geçireceğiz. Bu işlem sırasında kullanıcılar hiçbir kesinti yaşamayacak.

**Neden önemli:**
Blue-Green deployment'ın ana amacı budur. Yeni versiyonu (Green) test ettikten sonra, tek bir komutla production trafiğini yeni versiyona yönlendirebiliriz.

### 9.1: ALB Switch Role Variables Güncelle

```bash
# Control Node'da
cd /home/ubuntu/ansible-project

# Lokal makinenizde Terraform output'ları aldınız
# Bu değerleri Control Node'da role variables'a ekleyin

nano roles/alb-switch/vars/main.yml
```

**Lokal makinenizde Terraform output'ları alın:**
```bash
# Lokal makinenizde (terraform-files klasöründe)
terraform output
```

**Control Node'da vars/main.yml'i güncelleyin:**
```yaml
---
# ALB Configuration
alb_listener_arn: "arn:aws:elasticloadbalancing:us-east-1:...:listener/..."
blue_tg_arn: "arn:aws:elasticloadbalancing:us-east-1:...:targetgroup/phonebook-tg-blue/..."
green_tg_arn: "arn:aws:elasticloadbalancing:us-east-1:...:targetgroup/phonebook-tg-green/..."

# Health Check Configuration
green_server_health_url: "http://<GREEN_PRIVATE_IP>/health"
blue_server_health_url: "http://<BLUE_PRIVATE_IP>/health"

# Slack (isteğe bağlı)
slack_enabled: false
```

**Kaydet:** `Ctrl+O`, Enter, `Ctrl+X`

### 9.2: Green'e Switch Yap

```bash
# Control Node'da
cd /home/ubuntu/ansible-project

ansible-playbook playbook.yml --tags switch
```

**Ne Olacak:**
1. Green health check
2. Green healthy mi? → Evet
3. ALB listener'ı green'e yönlendir
4. Doğrula
5. Log kaydet

**Süre:** 30 saniye - 1 dakika

**Başarılı Çıktı:**
```
TASK [alb-switch : Assert Green deployment succeeded] **************************
ok: [localhost] => {
    "msg": "Successfully switched to GREEN environment"
}

PLAY RECAP *********************************************************************
localhost                  : ok=15   changed=2    unreachable=0    failed=0
```

### 9.3: Switch'i Doğrula

```bash
# ALB DNS'ini browser'da yenile
# http://phonebook-alb-1234567890.us-east-1.elb.amazonaws.com/

# "Green" yazmalı!

# Health check
curl http://phonebook-alb-1234567890.us-east-1.elb.amazonaws.com/health
# "environment": "Green" görmelisiniz
```

**Açıklama:** Production trafiği artık Green'de. Kullanıcılar yeni versiyonu görüyor.

---

## Adım 10: Rollback Test

**Bu adımda ne yapacağız:**
Green environment'ta bir sorun çıktığını simüle edip, otomatik rollback mekanizmasını test edeceğiz.

**Neden önemli:**
Production'da sorun çıktığında, hızlıca eski versiyona (Blue) dönebilmek kritik. Rollback mekanizmasının çalıştığından emin olmalıyız.

### 10.1: Green'i Bozalım (Simüle)

```bash
# Control Node'dan Green server'a bağlan
ssh -i ~/YourName-KeyPair.pem ubuntu@<GREEN_PRIVATE_IP>

# Flask uygulamasını durdur
sudo pkill -f phonebook-app.py

# Kontrol et
curl http://localhost/health
# Connection refused veya 503 görmeli

exit
```

### 10.2: Rollback Playbook'unu Çalıştır

```bash
# Control Node'da
cd /home/ubuntu/ansible-project

ansible-playbook playbook.yml --tags switch
```

**Ne Olacak:**
1. Green health check → **BAŞARISIZ!**
2. **Rescue bloğu çalışır:** Blue'ya rollback
3. Assert ile doğrula

**Başarılı Rollback Çıktısı:**
```
TASK [alb-switch : Fail fast if Green is not healthy] *************************
fatal: [localhost]: FAILED! => {
    "msg": "Green server is not healthy. Aborting deployment."
}

TASK [alb-switch : Deployment failed - initiating rollback to Blue] ***********
ok: [localhost] => {
    "msg": "Deployment to Green failed. Rolling back to Blue..."
}

TASK [alb-switch : Confirm Blue is active after rollback] *********************
ok: [localhost] => {
    "msg": "Successfully rolled back to BLUE environment"
}
```

### 10.3: Rollback'i Doğrula

```bash
# ALB DNS'ini browser'da kontrol et
# http://phonebook-alb-1234567890.us-east-1.elb.amazonaws.com/

# "Blue" yazmalı! (Geri döndük)
```

**Açıklama:** Otomatik rollback çalıştı. Production güvende, kullanıcılar kesintisiz Blue'yu görmeye devam ediyor.

### 10.4: Green'i Düzelt ve Tekrar Dene

```bash
# Green server'a bağlan
ssh -i ~/YourName-KeyPair.pem ubuntu@<GREEN_PRIVATE_IP>

# App'i tekrar başlat
cd /home/ubuntu
sudo nohup python3 phonebook-app.py > /dev/null 2>&1 &

# Health check
curl http://localhost/health
# 200 OK görmelisiniz

exit

# Control Node'da - Switch'i tekrar dene
cd /home/ubuntu/ansible-project
ansible-playbook playbook.yml --tags switch
```

**Bu sefer başarılı olmalı!** Green tekrar aktif.

---

## Troubleshooting

### Problem 1: SSH Connection Refused

**Hata:**
```
fatal: [db_server_phonebook]: UNREACHABLE! => {"msg": "Failed to connect"}
```

**Çözüm:**
```bash
# Security group kontrol
aws ec2 describe-security-groups \
  --filters "Name=tag:Name,Values=ansible-project-sec-gr_phonebook" \
  --query 'SecurityGroups[0].IpPermissions[?FromPort==`22`]'

# SSH key permission
chmod 400 ~/YourName-KeyPair.pem
```

### Problem 2: Vault Decrypt Hatası

**Hata:**
```
ERROR! Attempting to decrypt but no vault secrets found
```

**Çözüm:**
```bash
# Parameter Store'da şifre var mı?
aws ssm get-parameter --name "/ansible/phonebook/vault-password" --with-decryption

# Script çalışıyor mu?
./get-vault-password.sh

# Script permission
chmod +x get-vault-password.sh
```

### Problem 3: Dynamic Inventory Boş

**Hata:**
```
No hosts matched
```

**Çözüm:**
```bash
# IAM role kontrolü
aws sts get-caller-identity

# Instance'lar running mi?
aws ec2 describe-instances \
  --filters "Name=tag:Project,Values=phonebook" \
  --query 'Reservations[*].Instances[*].[Tags[?Key==`Name`].Value|[0],State.Name]'

# Debug mode
ansible-inventory -i inventory_aws_ec2.yml --list -vvv
```

### Problem 4: Terraform Null Resource Çalışmadı

**Belirti:** Control Node'da Ansible kurulu değil

**Çözüm:**
```bash
# Lokal makinenizde
cd ~/ansible-capstone-project/terraform-files

terraform taint null_resource.config
terraform apply --auto-approve
```

---

## Sonraki Adımlar

### Yapmayı Düşünebilirsiniz:

1. **Domain Ekle:**
   - Route53'te domain alın
   - ALB'ye CNAME ekleyin

2. **HTTPS Ekle:**
   - ACM'den SSL certificate alın
   - ALB'ye HTTPS listener ekleyin

3. **Monitoring:**
   - CloudWatch metrics
   - ALB access logs
   - X-Ray tracing

4. **CI/CD Pipeline:**
   - GitHub Actions ile otomatik deployment
   - Push olunca otomatik test ve deploy

5. **Scaling:**
   - Auto Scaling Groups
   - Multiple availability zones

6. **Database Backup:**
   - RDS'e geçiş
   - Automated backups

---

## Final Checklist

Tüm adımları tamamladıysanız:

- [x] GitHub'dan projeyi fork ettiniz
- [x] Lokal makinenize clone ettiniz
- [x] AWS CLI yapılandırdınız
- [x] SSH key hazırladınız
- [x] Terraform ile altyapı oluşturdunuz
- [x] Control Node'a bağlandınız
- [x] Control Node'da projeyi clone ettiniz
- [x] Ansible koleksiyonları kurdunuz
- [x] Dynamic inventory yapılandırdınız
- [x] Vault setup tamamladınız
- [x] Database deploy ettiniz
- [x] Blue ve Green server'ları deploy ettiniz
- [x] ALB'yi test ettiniz
- [x] Blue → Green switch yaptınız
- [x] Rollback test ettiniz

**TEBRİKLER! Production-ready Blue-Green Deployment projeniz hazır!**

---

## Ek Kaynaklar

- [Ansible Documentation](https://docs.ansible.com/)
- [AWS ALB Documentation](https://docs.aws.amazon.com/elasticloadbalancing/)
- [Blue-Green Deployment Patterns](https://martinfowler.com/bliki/BlueGreenDeployment.html)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [GitHub Guides](https://guides.github.com/)
- [GitHub Fork Documentation](https://docs.github.com/en/get-started/quickstart/fork-a-repo)

---

## Öğrenme Notları

Bu projede öğrendiğiniz konular:

**Git ve GitHub:**
- Repository fork etme
- Clone, commit, push işlemleri
- Version control best practices

**Terraform:**
- Infrastructure as Code
- AWS provider kullanımı
- Variables ve outputs
- Null resource provisioner

**Ansible:**
- Playbooks ve Roles
- Dynamic inventory (AWS EC2)
- Ansible Vault
- AWS Parameter Store entegrasyonu
- Block-rescue-always error handling
- Tags ile selective execution
- Health checks ve validations

**AWS:**
- EC2 instance management
- Application Load Balancer
- Target Groups
- Security Groups
- IAM roles ve policies
- Systems Manager Parameter Store

**DevOps Best Practices:**
- Infrastructure as Code
- Configuration Management
- Secrets management
- Blue-Green deployment
- Automated rollback
- Idempotency

---

**Son Güncelleme:** 2024-12-12
**Proje Repository:** https://github.com/refkylp/ansible-capstone-project
**Lisans:** Educational Use