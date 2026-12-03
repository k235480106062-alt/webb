# BÀI TẬP LỚN – LẬP TRÌNH WEB

## THÔNG TIN SINH VIÊN

- **Họ và tên:** Hoàng Văn Tài

- **Mã sinh viên:** K235480106062

- **Lớp:** K59.KTP

- **Học phần:** Lập trình Web

- **Tên miền:** vantaik59.click

- **Nền tảng ảo hóa:** VMware Workstation (Ubuntu Server)

- **Tên dự án:** BTL_Web_HoangVanTai_K235480106062

---

## TỔNG QUAN DỰ ÁN

Dự án xây dựng một hạ tầng máy chủ web hoàn chỉnh chạy trên máy ảo Linux (VMware), toàn bộ dịch vụ được đóng gói bằng Docker Compose và công khai ra Internet qua Cloudflare Tunnel với tên miền thật `vantaik59.click`.

### Các dịch vụ trong hệ thống

- **nginx:** Web server / Reverse Proxy, chạy 02 website bằng Virtual Host.

- **nodered:** Xây dựng Backend RESTful API bằng Node-RED.

- **mariadb:** Hệ quản trị cơ sở dữ liệu.

- **phpmyadmin:** Giao diện web quản trị MariaDB.

- **cloudflared:** Cloudflare Tunnel đưa dịch vụ ra Internet, không cần mở port trên router.

### Các tên miền phụ sử dụng

- **web1.vantaik59.click:** Website số 1 (Bài tập 1).

- **web2.vantaik59.click:** Website số 2 (Bài tập 1), sau đó nâng cấp gọi API (Bài tập 2).

- **web2.vantaik59.click/api/dssv:** Endpoint API do Node-RED xử lý, đi qua Nginx reverse proxy (Bài tập 2).

- **nodered.vantaik59.click:** Giao diện lập trình Node-RED.

- **pma.vantaik59.click:** Giao diện phpMyAdmin.

### Sơ đồ kiến trúc

```
Người dùng (Internet)
        |
        v
  Cloudflare (DNS + HTTPS)
        |
        v   (Cloudflare Tunnel)
  [cloudflared container]
        |
        +--> web1.vantaik59.click    --> nginx:80   (server_name web1)
        +--> web2.vantaik59.click    --> nginx:80   (server_name web2)
        |                                   |
        |                                   +-- location /api/ --> nodered:1880
        +--> nodered.vantaik59.click --> nodered:1880
        +--> pma.vantaik59.click     --> phpmyadmin:80 --> mariadb:3306
```

### Cấu trúc thư mục dự án

```
BTL_Web_HoangVanTai_K235480106062/
├── docker-compose.yml
├── README.md
├── images/
├── nginx/
│   ├── conf.d/
│   │   ├── web1.conf
│   │   └── web2.conf
│   └── html/
│       ├── web1/
│       │   └── index.html
│       └── web2/
│           └── index.html
├── nodered/
│   └── data/
└── mariadb/
    └── data/
```

---

# BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN

## Bước 1. Chuẩn bị tên miền trên Cloudflare

Bước này làm đầu tiên vì việc cập nhật nameserver cần một khoảng thời gian để có hiệu lực.

### 1.1. Đăng nhập Cloudflare và thêm tên miền

- Truy cập `https://dash.cloudflare.com`, đăng nhập (hoặc đăng ký) tài khoản Cloudflare.

- Chọn **Add a domain** (Thêm tên miền), nhập `vantaik59.click` rồi bấm **Continue**.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/08bd522a-f515-407b-bd99-74c2dee808b9" />

![Đăng nhập Cloudflare Dashboard](images/dang-nhap-cloudflare-dashboard.png)

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/750d18c1-c754-4af5-a7a7-482cd0aa2ff0" />

![Thêm tên miền vantaik59.click vào Cloudflare](images/them-ten-mien-vao-cloudflare.png)

- Chọn gói **Free** (miễn phí) ở trang chọn gói dịch vụ.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/df946980-d307-46fa-a0ce-9225ae00733c" />

![Chọn gói Free của Cloudflare](images/chon-goi-free-cloudflare.png)

### 1.2. Đổi nameserver tại nơi đăng ký tên miền

- Cloudflare sẽ cung cấp 02 nameserver (dạng `xxx.ns.cloudflare.com`). Ghi lại 02 giá trị này.

![Cloudflare cung cấp hai nameserver](images/cloudflare-cung-cap-hai-nameserver.png)

- Đăng nhập trang quản lý của nhà đăng ký tên miền `vantaik59.click`, tìm mục **Nameserver / DNS**, chọn **Custom nameserver** và thay bằng 02 nameserver của Cloudflare.

![Đổi nameserver tại nhà đăng ký tên miền](images/doi-nameserver-tai-nha-dang-ky-ten-mien.png)

- Quay lại Cloudflare, bấm **Check nameservers now**, chờ trạng thái chuyển sang **Active**.

![Tên miền ở trạng thái Active trên Cloudflare](images/ten-mien-trang-thai-active-tren-cloudflare.png)

---

## Bước 2. Cài đặt VMware Workstation và tạo máy ảo Linux

### 2.1. Cài đặt VMware Workstation

- Tải bộ cài VMware Workstation (Pro hoặc Player) và chạy file cài đặt trên Windows.

- Chọn **Next** qua các bước, chấp nhận điều khoản, giữ đường dẫn mặc định, bấm **Install** và **Finish**.


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/044323bd-025e-4db2-b7a6-bfd77cdf24a5" />

![Giao diện VMware Workstation sau khi cài đặt](images/giao-dien-vmware-workstation-sau-khi-cai-dat.png)

### 2.2. Tải file ISO Ubuntu Server

- Truy cập trang chủ Ubuntu, tải file ISO **Ubuntu Server 24.04 LTS** (hoặc 22.04 LTS).

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/fb40b1aa-cd82-4eb8-b76b-afba362b126d" />


![Tải file ISO Ubuntu Server](images/tai-file-iso-ubuntu-server.png)

### 2.3. Tạo máy ảo mới

- Trong VMware, chọn **File → New Virtual Machine**, chọn **Typical (recommended)** rồi **Next**.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/221540ef-3ef7-48fa-9fe9-7c65f63b41bf" />

![Tạo máy ảo mới trong VMware](images/tao-may-ao-moi-trong-vmware.png)

- Chọn **Installer disc image file (iso)**, bấm **Browse** và chọn file ISO Ubuntu Server vừa tải.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/81657c95-059f-423f-9e1c-02170b7e1037" />

![Chọn file ISO cài đặt Ubuntu Server](images/chon-file-iso-cai-dat-ubuntu-server.png)

- Đặt tên máy ảo là `Ubuntu_HoangVanTai_K235480106062` và chọn thư mục lưu trữ.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/9c4907db-4bd0-4eec-9de8-0e19fa71d774" />

![Đặt tên máy ảo và đường dẫn lưu trữ](images/dat-ten-may-ao-va-duong-dan-luu-tru.png)

- Chọn dung lượng ổ đĩa **40 GB**, chọn **Store virtual disk as a single file**.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/17298fd7-f3c8-486d-a9f8-f6b8d2d27edf" />

![Cấu hình dung lượng ổ đĩa cho máy ảo](images/cau-hinh-dung-luong-o-dia-cho-may-ao.png)

- Bấm **Customize Hardware**, đặt **Memory = 4096 MB**, **Processors = 2**, **Network Adapter = NAT**, sau đó **Close → Finish**.


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/24a582e7-8a66-4403-bdb0-73cbfa13252e" />

![Tổng quan cấu hình máy ảo trước khi khởi động](images/tong-quan-cau-hinh-may-ao-truoc-khi-khoi-dong.png)

### 2.4. Cài đặt hệ điều hành Ubuntu Server

- Bấm **Power on this virtual machine**. Trình cài đặt Ubuntu Server khởi động.

![Khởi động trình cài đặt Ubuntu Server](images/khoi-dong-trinh-cai-dat-ubuntu-server.png)

- Chọn ngôn ngữ **English**, bàn phím giữ mặc định.

![Chọn ngôn ngữ và bàn phím](images/chon-ngon-ngu-va-ban-phim.png)

- Chọn **Ubuntu Server**, giữ nguyên cấu hình mạng (DHCP), bỏ qua proxy, giữ mirror mặc định.

![Cấu hình mạng và mirror khi cài đặt](images/cau-hinh-mang-va-mirror-khi-cai-dat.png)

- Chọn **Use an entire disk** cho cấu hình ổ đĩa và xác nhận **Done → Continue**.

![Cấu hình ổ đĩa khi cài đặt Ubuntu](images/cau-hinh-o-dia-khi-cai-dat-ubuntu.png)

- Điền thông tin tài khoản:

  - Your name: `Hoang Van Tai`

  - Your server's name: `ubuntu-k235480106062`

  - Username: `tai`

  - Password: đặt mật khẩu của bạn.

![Thiết lập tài khoản người dùng Ubuntu](images/thiet-lap-tai-khoan-nguoi-dung-ubuntu.png)

- Ở bước **SSH Setup**, tích chọn **Install OpenSSH server** để có thể điều khiển máy ảo từ CMD trên Windows.

![Chọn cài đặt OpenSSH server](images/chon-cai-dat-openssh-server.png)

- Bỏ qua phần chọn **Featured Server Snaps**, chờ quá trình cài đặt hoàn tất rồi chọn **Reboot Now**.

![Cài đặt Ubuntu Server hoàn tất](images/cai-dat-ubuntu-server-hoan-tat.png)

---

## Bước 3. Đăng nhập máy ảo và kết nối SSH bằng CMD

### 3.1. Đăng nhập và xem địa chỉ IP

- Sau khi khởi động lại, đăng nhập bằng tài khoản `tai` trên cửa sổ VMware.

- Chạy lệnh sau để xem địa chỉ IP của máy ảo:

```bash
ip a
```

![Đăng nhập Ubuntu và xem địa chỉ IP](images/dang-nhap-ubuntu-va-xem-dia-chi-ip.png)

### 3.2. Kết nối SSH từ CMD của Windows

- Trên Windows, nhấn `Windows + R`, gõ `cmd`, Enter để mở **Command Prompt**.

- Kết nối SSH tới máy ảo (thay `192.168.x.x` bằng IP vừa xem được):

```cmd
ssh tai@192.168.x.x
```

- Gõ `yes` khi được hỏi xác nhận fingerprint, sau đó nhập mật khẩu.

![Kết nối SSH tới máy ảo bằng CMD](images/ket-noi-ssh-toi-may-ao-bang-cmd.png)

> Từ bước này trở đi, toàn bộ lệnh Linux được gõ trong cửa sổ CMD đã SSH vào máy ảo, giúp dễ sao chép và dán mã cấu hình.

### 3.3. Cập nhật hệ thống và đặt múi giờ

```bash
sudo apt update && sudo apt upgrade -y
```

```bash
sudo timedatectl set-timezone Asia/Ho_Chi_Minh
```

```bash
timedatectl
```

![Cập nhật hệ thống và đặt múi giờ Việt Nam](images/cap-nhat-he-thong-va-dat-mui-gio-viet-nam.png)

---

## Bước 4. Cài đặt Docker và Docker Compose

### 4.1. Cài các gói cần thiết và thêm khóa GPG của Docker

```bash
sudo apt install -y ca-certificates curl gnupg
```

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
```

```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

![Thêm khóa GPG của Docker](images/them-khoa-gpg-cua-docker.png)

### 4.2. Thêm kho lưu trữ (repository) của Docker

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

```bash
sudo apt update
```

![Thêm repository Docker vào hệ thống](images/them-repository-docker-vao-he-thong.png)

### 4.3. Cài đặt Docker Engine và Docker Compose

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

![Cài đặt Docker Engine và Docker Compose](images/cai-dat-docker-engine-va-docker-compose.png)

### 4.4. Cho phép chạy Docker không cần sudo

```bash
sudo systemctl enable --now docker
```

```bash
sudo usermod -aG docker $USER
```

```bash
newgrp docker
```

![Thêm người dùng vào nhóm docker](images/them-nguoi-dung-vao-nhom-docker.png)

### 4.5. Kiểm tra cài đặt

```bash
docker --version
```

```bash
docker compose version
```

```bash
docker run hello-world
```

![Kiểm tra phiên bản Docker và Docker Compose](images/kiem-tra-phien-ban-docker-va-docker-compose.png)

![Chạy container hello-world thành công](images/chay-container-hello-world-thanh-cong.png)

---

## Bước 5. Tạo cấu trúc thư mục dự án

```bash
cd ~
```

```bash
mkdir -p BTL_Web_HoangVanTai_K235480106062
```

```bash
cd BTL_Web_HoangVanTai_K235480106062
```

```bash
mkdir -p images nginx/conf.d nginx/html/web1 nginx/html/web2 nodered/data mariadb/data
```

```bash
sudo apt install -y tree
```

```bash
tree
```

![Cấu trúc thư mục dự án](images/cau-truc-thu-muc-du-an.png)

---

## Bước 6. Tạo Cloudflare Tunnel và lấy token

- Truy cập `https://one.dash.cloudflare.com` (Cloudflare Zero Trust), tạo tài khoản Zero Trust và chọn gói **Free** nếu được yêu cầu.

![Truy cập Cloudflare Zero Trust](images/truy-cap-cloudflare-zero-trust.png)

- Vào **Networks → Tunnels** (hoặc **Access → Tunnels**), bấm **Create a tunnel**.

![Tạo tunnel mới trong Cloudflare Zero Trust](images/tao-tunnel-moi-trong-cloudflare-zero-trust.png)

- Chọn loại **Cloudflared**, đặt tên tunnel là `tunnel-hoangvantai-k235480106062`, bấm **Save tunnel**.

![Đặt tên cho Cloudflare Tunnel](images/dat-ten-cho-cloudflare-tunnel.png)

- Ở phần **Install and run connectors**, chọn môi trường **Docker**. Cloudflare hiển thị lệnh có dạng:

```
docker run cloudflare/cloudflared:latest tunnel --no-autoupdate run --token eyJhIjoi....
```

- Sao chép đoạn **token** (chuỗi dài bắt đầu bằng `eyJ`) phía sau `--token`. Token này sẽ được dán trực tiếp vào file `docker-compose.yml` ở bước sau.

![Lấy token của Cloudflare Tunnel](images/lay-token-cua-cloudflare-tunnel.png)

> Chưa bấm **Next** ở bước này, phần cấu hình Public Hostname sẽ làm sau khi các container đã chạy (Bước 11).

---

## Bước 7. Viết file docker-compose.yml

Tạo file bằng trình soạn thảo `nano`:

```bash
cd ~/BTL_Web_HoangVanTai_K235480106062
```

```bash
nano docker-compose.yml
```

Dán nội dung sau (thay `<DÁN_TOKEN_CỦA_BẠN>` bằng token đã sao chép ở Bước 6):

```yaml
services:
  nginx:
    image: nginx:alpine
    container_name: nginx_k235480106062
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/html:/usr/share/nginx/html:ro
    depends_on:
      - nodered

  nodered:
    image: nodered/node-red:latest
    container_name: nodered_k235480106062
    restart: unless-stopped
    environment:
      - TZ=Asia/Ho_Chi_Minh
    ports:
      - "1880:1880"
    volumes:
      - ./nodered/data:/data

  mariadb:
    image: mariadb:11.4
    container_name: mariadb_k235480106062
    restart: unless-stopped
    environment:
      - MARIADB_ROOT_PASSWORD=Tai_K59_2026
      - MARIADB_DATABASE=btl_web
      - MARIADB_USER=tai
      - MARIADB_PASSWORD=Tai_K59_2026
      - TZ=Asia/Ho_Chi_Minh
    volumes:
      - ./mariadb/data:/var/lib/mysql

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin_k235480106062
    restart: unless-stopped
    environment:
      - PMA_HOST=mariadb
      - PMA_PORT=3306
    ports:
      - "8080:80"
    depends_on:
      - mariadb

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared_k235480106062
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token <DÁN_TOKEN_CỦA_BẠN>
    depends_on:
      - nginx
      - nodered
      - phpmyadmin
```

Lưu file: nhấn `Ctrl + O`, `Enter`, sau đó `Ctrl + X` để thoát.

![Soạn file docker-compose.yml bằng nano](images/soan-file-docker-compose-yml-bang-nano.png)

Kiểm tra nội dung file và cú pháp:

```bash
cat docker-compose.yml
```

```bash
docker compose config --quiet && echo "Cu phap hop le"
```

![Kiểm tra cú pháp file docker-compose.yml](images/kiem-tra-cu-phap-file-docker-compose-yml.png)

### Giải thích cấu hình

- **nginx:** Mở port 80, gắn thư mục cấu hình `conf.d` và thư mục website `html` vào container.

- **nodered:** Lưu dữ liệu flow tại `./nodered/data` để không bị mất khi khởi động lại container.

- **mariadb:** Khai báo mật khẩu root, tạo sẵn database `btl_web`, dữ liệu lưu tại `./mariadb/data`.

- **phpmyadmin:** Kết nối tới dịch vụ `mariadb` thông qua tên service trong mạng nội bộ của Docker Compose.

- **cloudflared:** Chạy tunnel bằng token, truy cập các service khác qua tên container (nginx, nodered, phpmyadmin).

---

## Bước 8. Cấu hình Nginx cho 02 Virtual Host

### 8.1. Cấu hình website số 1

```bash
nano nginx/conf.d/web1.conf
```

```nginx
server {
    listen 80;
    server_name web1.vantaik59.click;

    root /usr/share/nginx/html/web1;
    index index.html;

    access_log /var/log/nginx/web1.access.log;
    error_log  /var/log/nginx/web1.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

![Soạn file cấu hình Nginx cho web1](images/soan-file-cau-hinh-nginx-cho-web1.png)

### 8.2. Cấu hình website số 2

```bash
nano nginx/conf.d/web2.conf
```

```nginx
server {
    listen 80;
    server_name web2.vantaik59.click;

    root /usr/share/nginx/html/web2;
    index index.html;

    access_log /var/log/nginx/web2.access.log;
    error_log  /var/log/nginx/web2.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

![Soạn file cấu hình Nginx cho web2](images/soan-file-cau-hinh-nginx-cho-web2.png)

### Giải thích

- Nginx phân biệt website dựa vào `server_name`. Khi trình duyệt truy cập `web1.vantaik59.click`, Nginx dùng thư mục `web1`; khi truy cập `web2.vantaik59.click`, Nginx dùng thư mục `web2`.

- Cả hai cùng lắng nghe port 80 trong một container Nginx duy nhất (Virtual Host dựa trên tên).

---

## Bước 9. Tạo mã nguồn 02 website

### 9.1. Website số 1

```bash
nano nginx/html/web1/index.html
```

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website 1 - Hoàng Văn Tài - K235480106062</title>
    <style>
        * { box-sizing: border-box; }
        body {
            margin: 0;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: Arial, Helvetica, sans-serif;
            background: linear-gradient(135deg, #1e3c72, #2a5298);
            color: #222;
        }
        .card {
            width: 92%;
            max-width: 620px;
            background: #fff;
            border-radius: 14px;
            padding: 32px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }
        h1 { margin: 0 0 6px; color: #1e3c72; text-align: center; }
        h3 { margin: 0 0 20px; text-align: center; color: #555; font-weight: normal; }
        ul { list-style: none; padding: 0; margin: 0; }
        li { padding: 10px 0; border-bottom: 1px solid #eee; font-size: 17px; }
        li b { display: inline-block; width: 160px; color: #1e3c72; }
        .foot { margin-top: 20px; text-align: center; color: #888; font-size: 14px; }
    </style>
</head>
<body>
    <div class="card">
        <h1>WEBSITE SỐ 1</h1>
        <h3>BÀI TẬP LỚN - BÀI TẬP 1: MULTI-DOMAIN HOSTING</h3>
        <ul>
            <li><b>Họ và tên:</b> Hoàng Văn Tài</li>
            <li><b>Mã sinh viên:</b> K235480106062</li>
            <li><b>Lớp:</b> K59.KTP</li>
            <li><b>Học phần:</b> Lập trình Web</li>
            <li><b>Tên miền:</b> web1.vantaik59.click</li>
        </ul>
        <div class="foot">Chạy trên Docker + Nginx + Cloudflare Tunnel</div>
    </div>
</body>
</html>
```

![Soạn mã nguồn HTML cho website số 1](images/soan-ma-nguon-html-cho-website-so-1.png)

### 9.2. Website số 2 (phiên bản của Bài tập 1)

```bash
nano nginx/html/web2/index.html
```

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website 2 - Hoàng Văn Tài - K235480106062</title>
    <style>
        * { box-sizing: border-box; }
        body {
            margin: 0;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: Arial, Helvetica, sans-serif;
            background: linear-gradient(135deg, #134e5e, #71b280);
            color: #222;
        }
        .card {
            width: 92%;
            max-width: 620px;
            background: #fff;
            border-radius: 14px;
            padding: 32px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }
        h1 { margin: 0 0 6px; color: #134e5e; text-align: center; }
        h3 { margin: 0 0 20px; text-align: center; color: #555; font-weight: normal; }
        ul { list-style: none; padding: 0; margin: 0; }
        li { padding: 10px 0; border-bottom: 1px solid #eee; font-size: 17px; }
        li b { display: inline-block; width: 160px; color: #134e5e; }
        .foot { margin-top: 20px; text-align: center; color: #888; font-size: 14px; }
    </style>
</head>
<body>
    <div class="card">
        <h1>WEBSITE SỐ 2</h1>
        <h3>BÀI TẬP LỚN - BÀI TẬP 1: MULTI-DOMAIN HOSTING</h3>
        <ul>
            <li><b>Họ và tên:</b> Hoàng Văn Tài</li>
            <li><b>Mã sinh viên:</b> K235480106062</li>
            <li><b>Lớp:</b> K59.KTP</li>
            <li><b>Học phần:</b> Lập trình Web</li>
            <li><b>Tên miền:</b> web2.vantaik59.click</li>
        </ul>
        <div class="foot">Chạy trên Docker + Nginx + Cloudflare Tunnel</div>
    </div>
</body>
</html>
```

![Soạn mã nguồn HTML cho website số 2](images/soan-ma-nguon-html-cho-website-so-2.png)

---

## Bước 10. Khởi chạy hệ thống bằng Docker Compose

### 10.1. Phân quyền thư mục dữ liệu của Node-RED

Container Node-RED chạy bằng user có UID 1000 nên cần cấp quyền cho thư mục dữ liệu để tránh lỗi `EACCES`:

```bash
sudo chown -R 1000:1000 nodered/data
```

![Phân quyền thư mục dữ liệu Node-RED](images/phan-quyen-thu-muc-du-lieu-node-red.png)

### 10.2. Tải image và chạy container

```bash
docker compose pull
```

![Tải các image Docker về máy](images/tai-cac-image-docker-ve-may.png)

```bash
docker compose up -d
```

![Khởi chạy các container bằng docker compose up](images/khoi-chay-cac-container-bang-docker-compose-up.png)

### 10.3. Kiểm tra trạng thái các container

```bash
docker compose ps
```

![Trạng thái các container đang chạy](images/trang-thai-cac-container-dang-chay.png)

### 10.4. Kiểm tra log của cloudflared

```bash
docker compose logs cloudflared --tail 20
```

- Log cần xuất hiện dòng **Registered tunnel connection**, chứng tỏ tunnel đã kết nối thành công tới Cloudflare.

![Log cloudflared kết nối tunnel thành công](images/log-cloudflared-ket-noi-tunnel-thanh-cong.png)

### 10.5. Kiểm tra Nginx nội bộ

```bash
docker compose exec nginx nginx -t
```

```bash
curl -H "Host: web1.vantaik59.click" http://localhost
```

```bash
curl -H "Host: web2.vantaik59.click" http://localhost
```

![Kiểm tra cấu hình Nginx và truy cập nội bộ bằng curl](images/kiem-tra-cau-hinh-nginx-va-truy-cap-noi-bo-bang-curl.png)

---

## Bước 11. Cấu hình Public Hostname cho Cloudflare Tunnel

- Quay lại trang tạo tunnel trên Cloudflare Zero Trust. Khi tunnel hiển thị trạng thái **Connected**, bấm **Next**.

![Tunnel hiển thị trạng thái Connected](images/tunnel-hien-thi-trang-thai-connected.png)

- Chuyển sang tab **Public Hostname** (Published application routes) và thêm lần lượt 04 hostname:

  - Subdomain `web1`, Domain `vantaik59.click`, Service Type `HTTP`, URL `nginx:80`.

  - Subdomain `web2`, Domain `vantaik59.click`, Service Type `HTTP`, URL `nginx:80`.

  - Subdomain `nodered`, Domain `vantaik59.click`, Service Type `HTTP`, URL `nodered:1880`.

  - Subdomain `pma`, Domain `vantaik59.click`, Service Type `HTTP`, URL `phpmyadmin:80`.

![Thêm Public Hostname cho web1](images/them-public-hostname-cho-web1.png)

![Thêm Public Hostname cho web2](images/them-public-hostname-cho-web2.png)

![Thêm Public Hostname cho Node-RED](images/them-public-hostname-cho-node-red.png)

![Thêm Public Hostname cho phpMyAdmin](images/them-public-hostname-cho-phpmyadmin.png)

![Danh sách Public Hostname của tunnel](images/danh-sach-public-hostname-cua-tunnel.png)

- Cloudflare tự động tạo các bản ghi **CNAME** trỏ về tunnel. Kiểm tra tại **Cloudflare Dashboard → vantaik59.click → DNS → Records**.

![Các bản ghi DNS CNAME được tạo tự động](images/cac-ban-ghi-dns-cname-duoc-tao-tu-dong.png)

---

## Bước 12. Kiểm tra kết quả trên trình duyệt qua tên miền thật

### 12.1. Website số 1

- Mở trình duyệt, truy cập `https://web1.vantaik59.click`.

![Website số 1 chạy trên tên miền web1.vantaik59.click](images/website-so-1-chay-tren-ten-mien-web1-vantaik59-click.png)

### 12.2. Website số 2

- Truy cập `https://web2.vantaik59.click`.

![Website số 2 chạy trên tên miền web2.vantaik59.click](images/website-so-2-chay-tren-ten-mien-web2-vantaik59-click.png)

### 12.3. Node-RED

- Truy cập `https://nodered.vantaik59.click`.

![Giao diện Node-RED trên tên miền nodered.vantaik59.click](images/giao-dien-node-red-tren-ten-mien-nodered-vantaik59-click.png)

### 12.4. phpMyAdmin

- Truy cập `https://pma.vantaik59.click`, đăng nhập với tài khoản `root` và mật khẩu `Tai_K59_2026`.

![Trang đăng nhập phpMyAdmin trên tên miền pma.vantaik59.click](images/trang-dang-nhap-phpmyadmin-tren-ten-mien-pma-vantaik59-click.png)

![Giao diện phpMyAdmin sau khi đăng nhập và thấy database btl_web](images/giao-dien-phpmyadmin-sau-khi-dang-nhap-va-thay-database-btl-web.png)

---

## TỔNG KẾT VÀ BÀI HỌC KINH NGHIỆM – BÀI TẬP 1

### Kết quả đạt được

- Dựng thành công máy ảo Ubuntu Server trên VMware Workstation.

- Cài đặt Docker và Docker Compose hoàn chỉnh.

- Chạy đồng thời 05 dịch vụ: nginx, nodered, mariadb, phpmyadmin, cloudflared bằng một file `docker-compose.yml`.

- Cấu hình Nginx Virtual Host chạy độc lập 02 website trên 02 tên miền phụ, công khai ra Internet bằng Cloudflare Tunnel.

### Các lỗi kỹ thuật thường gặp, cách khắc phục và kiến thức rút ra

- **Lỗi `permission denied` khi chạy lệnh docker:**

  - Nguyên nhân: Người dùng chưa thuộc nhóm `docker`.

  - Khắc phục: Chạy `sudo usermod -aG docker $USER` rồi `newgrp docker` (hoặc đăng nhập lại).

- **Container Node-RED liên tục khởi động lại, log báo `EACCES: permission denied`:**

  - Nguyên nhân: Thư mục `nodered/data` thuộc về user root, trong khi Node-RED chạy với UID 1000.

  - Khắc phục: Chạy `sudo chown -R 1000:1000 nodered/data` rồi `docker compose restart nodered`.

- **Trình duyệt báo lỗi 1033 hoặc 502 Bad Gateway khi vào tên miền:**

  - Nguyên nhân: Cloudflared chưa kết nối, hoặc URL service trong Public Hostname sai tên container.

  - Khắc phục: Kiểm tra `docker compose logs cloudflared`, đảm bảo dùng đúng tên service (`nginx:80`, `nodered:1880`, `phpmyadmin:80`).

- **Tên miền không truy cập được dù đã cấu hình:**

  - Nguyên nhân: Nameserver chưa được cập nhật hoàn toàn, tên miền chưa ở trạng thái Active.

  - Khắc phục: Chờ nameserver lan truyền, kiểm tra trạng thái Active trên Cloudflare.

- **Cả hai tên miền cùng hiển thị một website:**

  - Nguyên nhân: Giá trị `server_name` trong Nginx sai chính tả nên Nginx dùng server block mặc định.

  - Khắc phục: Sửa đúng `server_name`, chạy `nginx -t` rồi `nginx -s reload`.

- **Máy ảo không có mạng hoặc không SSH được:**

  - Nguyên nhân: Card mạng VMware chưa ở chế độ NAT, hoặc chưa cài OpenSSH.

  - Khắc phục: Chọn lại **Network Adapter = NAT**, cài `openssh-server` bằng `sudo apt install openssh-server`.

### Kiến thức rút ra

- Hiểu quy trình dựng một hệ thống web từ máy ảo đến Internet: ảo hóa → container → reverse proxy → tunnel → DNS.

- Docker Compose giúp quản lý nhiều dịch vụ trong một file duy nhất, các service giao tiếp với nhau bằng tên service trong mạng nội bộ.

- Cloudflare Tunnel giúp công khai dịch vụ ra Internet mà không cần IP tĩnh hay mở port trên router, đồng thời có sẵn HTTPS.

- Nginx Virtual Host cho phép nhiều website dùng chung một máy chủ và một port, phân biệt bằng `server_name`.

---

# BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

> Bài tập 2 kế thừa toàn bộ hạ tầng của Bài tập 1 (các container vẫn đang chạy).

## Bước 1. Kiểm tra hạ tầng kế thừa từ Bài tập 1

```bash
cd ~/BTL_Web_HoangVanTai_K235480106062
```

```bash
docker compose ps
```

![Hạ tầng Bài tập 1 vẫn đang hoạt động](images/ha-tang-bai-tap-1-van-dang-hoat-dong.png)

---

## Bước 2. Thiết kế API

- **Endpoint:** `https://web2.vantaik59.click/api/dssv`

- **Phương thức:** `GET`

- **Tham số truy vấn (tùy chọn):**

  - `sort`: `desc` (mặc định, giảm dần theo số tiền) hoặc `asc` (tăng dần).

  - `min`: số tiền tối thiểu, chỉ lấy sinh viên có `money >= min`.

- **Thuật toán xử lý dữ liệu (do sinh viên tự thiết kế):**

  - Lọc danh sách theo điều kiện `money >= min`.

  - Sắp xếp danh sách theo `money` tăng dần hoặc giảm dần.

  - Gán thứ hạng (`rank`) theo thứ tự sau sắp xếp.

  - Phân loại (`level`): `money >= 500` là **Giàu**, `money >= 200` là **Khá**, còn lại là **Trung bình**.

  - Tính thống kê: số lượng, tổng tiền, trung bình.

- **Định dạng JSON phản hồi:**

```json
{
  "ok": 1,
  "msg": "thành công",
  "dssv": [
    { "rank": 1, "name": "Hoàng Văn Tài", "money": 850, "level": "Giàu" },
    { "rank": 2, "name": "David", "money": 456, "level": "Khá" }
  ],
  "thongke": { "so_luong": 2, "tong": 1306, "trung_binh": 653 }
}
```

---

## Bước 3. Xây dựng Backend API bằng Node-RED

### 3.1. Mở giao diện Node-RED

- Truy cập `https://nodered.vantaik59.click` (hoặc `http://IP-máy-ảo:1880`).

![Mở giao diện lập trình Node-RED](images/mo-giao-dien-lap-trinh-node-red.png)

### 3.2. Kéo thả node `http in`

- Từ bảng **Palette** bên trái, kéo node **http in** (nhóm *network*) vào vùng làm việc.

- Nhấp đúp để cấu hình:

  - Method: `GET`

  - URL: `/api/dssv`

  - Name: `GET /api/dssv`

![Cấu hình node http in](images/cau-hinh-node-http-in.png)

### 3.3. Kéo thả node `function`

- Kéo node **function** (nhóm *function*) vào vùng làm việc, nhấp đúp để cấu hình:

  - Name: `Xử lý danh sách SV`

  - Tab **On Message**, dán đoạn mã sau:

```javascript
const ds = [
    { name: "Hoàng Văn Tài", money: 850 },
    { name: "Cốp", money: 123 },
    { name: "David", money: 456 },
    { name: "Lan", money: 320 },
    { name: "Minh", money: 90 }
];

const q = msg.req.query || {};
const min = Number(q.min) || 0;
const order = q.sort === "asc" ? "asc" : "desc";

let list = ds.filter(s => s.money >= min);

list.sort((a, b) => order === "asc" ? a.money - b.money : b.money - a.money);

list = list.map((s, i) => ({
    rank: i + 1,
    name: s.name,
    money: s.money,
    level: s.money >= 500 ? "Giàu" : (s.money >= 200 ? "Khá" : "Trung bình")
}));

const total = list.reduce((t, s) => t + s.money, 0);

msg.payload = {
    ok: 1,
    msg: "thành công",
    dssv: list,
    thongke: {
        so_luong: list.length,
        tong: total,
        trung_binh: list.length ? Math.round(total / list.length) : 0
    }
};

return msg;
```

![Cấu hình node function với thuật toán xử lý dữ liệu](images/cau-hinh-node-function-voi-thuat-toan-xu-ly-du-lieu.png)

### 3.4. Kéo thả node `http response`

- Kéo node **http response** (nhóm *network*) vào vùng làm việc, nhấp đúp để cấu hình:

  - Status code: `200`

  - Headers: bấm **add**, đặt Name = `Content-Type`, Value = `application/json; charset=utf-8`

![Cấu hình node http response](images/cau-hinh-node-http-response.png)

### 3.5. Nối dây và triển khai (Deploy)

- Nối dây theo thứ tự: **http in → function → http response**.

- Bấm nút **Deploy** màu đỏ ở góc trên bên phải.

![Flow hoàn chỉnh http in - function - http response](images/flow-hoan-chinh-http-in-function-http-response.png)

![Deploy flow thành công](images/deploy-flow-thanh-cong.png)

### 3.6. (Tùy chọn) Nhập nhanh flow bằng JSON

- Nếu muốn nhập nhanh, vào menu **☰ → Import**, dán đoạn JSON dưới đây, bấm **Import** rồi **Deploy**:

```json
[
  {
    "id": "flow_tai_k235480106062",
    "type": "tab",
    "label": "API Hoàng Văn Tài",
    "disabled": false,
    "info": ""
  },
  {
    "id": "a1b2c3d4e5f60001",
    "type": "http in",
    "z": "flow_tai_k235480106062",
    "name": "GET /api/dssv",
    "url": "/api/dssv",
    "method": "get",
    "upload": false,
    "swaggerDoc": "",
    "x": 150,
    "y": 100,
    "wires": [["a1b2c3d4e5f60002"]]
  },
  {
    "id": "a1b2c3d4e5f60002",
    "type": "function",
    "z": "flow_tai_k235480106062",
    "name": "Xử lý danh sách SV",
    "func": "const ds = [\n  { name: 'Hoàng Văn Tài', money: 850 },\n  { name: 'Cốp', money: 123 },\n  { name: 'David', money: 456 },\n  { name: 'Lan', money: 320 },\n  { name: 'Minh', money: 90 }\n];\nconst q = msg.req.query || {};\nconst min = Number(q.min) || 0;\nconst order = q.sort === 'asc' ? 'asc' : 'desc';\nlet list = ds.filter(s => s.money >= min);\nlist.sort((a, b) => order === 'asc' ? a.money - b.money : b.money - a.money);\nlist = list.map((s, i) => ({ rank: i + 1, name: s.name, money: s.money, level: s.money >= 500 ? 'Giàu' : (s.money >= 200 ? 'Khá' : 'Trung bình') }));\nconst total = list.reduce((t, s) => t + s.money, 0);\nmsg.payload = { ok: 1, msg: 'thành công', dssv: list, thongke: { so_luong: list.length, tong: total, trung_binh: list.length ? Math.round(total / list.length) : 0 } };\nreturn msg;",
    "outputs": 1,
    "timeout": 0,
    "noerr": 0,
    "initialize": "",
    "finalize": "",
    "libs": [],
    "x": 400,
    "y": 100,
    "wires": [["a1b2c3d4e5f60003"]]
  },
  {
    "id": "a1b2c3d4e5f60003",
    "type": "http response",
    "z": "flow_tai_k235480106062",
    "name": "",
    "statusCode": "200",
    "headers": {
      "Content-Type": "application/json; charset=utf-8"
    },
    "x": 650,
    "y": 100,
    "wires": []
  }
]
```

---

## Bước 4. Kiểm thử API trực tiếp trên Node-RED (chưa qua Nginx)

```bash
curl http://localhost:1880/api/dssv
```

```bash
curl "http://localhost:1880/api/dssv?sort=asc&min=100"
```

![Kiểm thử API Node-RED bằng curl](images/kiem-thu-api-node-red-bang-curl.png)

---

## Bước 5. Cấu hình Nginx reverse proxy cho API

### 5.1. Sửa file cấu hình website số 2

```bash
nano nginx/conf.d/web2.conf
```

Thay toàn bộ nội dung bằng cấu hình sau (đã thêm khối `location /api/`):

```nginx
server {
    listen 80;
    server_name web2.vantaik59.click;

    root /usr/share/nginx/html/web2;
    index index.html;

    access_log /var/log/nginx/web2.access.log;
    error_log  /var/log/nginx/web2.error.log;

    location / {
        try_files $uri $uri/ =404;
    }

    location /api/ {
        proxy_pass http://nodered:1880/api/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        add_header Access-Control-Allow-Origin * always;
    }
}
```

![Cấu hình Nginx reverse proxy cho API](images/cau-hinh-nginx-reverse-proxy-cho-api.png)

### 5.2. Kiểm tra cú pháp và nạp lại cấu hình

```bash
docker compose exec nginx nginx -t
```

```bash
docker compose exec nginx nginx -s reload
```

![Kiểm tra và nạp lại cấu hình Nginx](images/kiem-tra-va-nap-lai-cau-hinh-nginx.png)

### 5.3. Kiểm thử API đi qua Nginx

```bash
curl -H "Host: web2.vantaik59.click" http://localhost/api/dssv
```

![Kiểm thử API đi qua Nginx reverse proxy](images/kiem-thu-api-di-qua-nginx-reverse-proxy.png)

### Giải thích

- `location /api/` bắt mọi yêu cầu có đường dẫn bắt đầu bằng `/api/`.

- `proxy_pass http://nodered:1880/api/` chuyển tiếp yêu cầu sang container Node-RED qua mạng nội bộ Docker.

- Trình duyệt chỉ giao tiếp với **một tên miền duy nhất** (`web2.vantaik59.click`) cho cả giao diện và API nên không phát sinh lỗi **CORS**.

- Giao diện gọi API bằng đường dẫn tương đối `/api/dssv` nên tự động dùng **HTTPS** như trang web, không gặp lỗi **Mixed Content**.

---

## Bước 6. Lập trình Frontend gọi API bằng fetch

```bash
nano nginx/html/web2/index.html
```

Thay toàn bộ nội dung bằng mã sau:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website 2 - Hoàng Văn Tài - K235480106062</title>
    <style>
        * { box-sizing: border-box; }
        body {
            margin: 0;
            padding: 24px 12px;
            min-height: 100vh;
            font-family: Arial, Helvetica, sans-serif;
            background: linear-gradient(135deg, #134e5e, #71b280);
            color: #222;
        }
        .card {
            max-width: 820px;
            margin: 0 auto;
            background: #fff;
            border-radius: 14px;
            padding: 28px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }
        h1 { margin: 0 0 4px; color: #134e5e; text-align: center; }
        h3 { margin: 0 0 18px; text-align: center; color: #555; font-weight: normal; }
        .info { list-style: none; padding: 0; margin: 0 0 22px; }
        .info li { padding: 8px 0; border-bottom: 1px solid #eee; font-size: 16px; }
        .info b { display: inline-block; width: 150px; color: #134e5e; }
        .toolbar { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; margin-bottom: 14px; }
        .toolbar select, .toolbar input, .toolbar button {
            padding: 9px 12px; font-size: 15px; border: 1px solid #bbb; border-radius: 6px;
        }
        .toolbar button { background: #134e5e; color: #fff; border: none; cursor: pointer; }
        .toolbar button:hover { background: #0e3a47; }
        table { width: 100%; border-collapse: collapse; margin-top: 8px; }
        th, td { padding: 10px; border: 1px solid #ddd; text-align: center; }
        th { background: #134e5e; color: #fff; }
        tr:nth-child(even) { background: #f4f9f6; }
        .status { margin: 8px 0; font-style: italic; color: #555; }
        .error { color: #c0392b; font-weight: bold; }
        .stats { margin-top: 14px; padding: 12px; background: #eaf5ee; border-radius: 8px; }
    </style>
</head>
<body>
    <div class="card">
        <h1>WEBSITE SỐ 2</h1>
        <h3>BÀI TẬP LỚN - BÀI TẬP 2: TÍCH HỢP DỊCH VỤ API</h3>

        <ul class="info">
            <li><b>Họ và tên:</b> Hoàng Văn Tài</li>
            <li><b>Mã sinh viên:</b> K235480106062</li>
            <li><b>Lớp:</b> K59.KTP</li>
            <li><b>Học phần:</b> Lập trình Web</li>
            <li><b>Tên miền:</b> web2.vantaik59.click</li>
        </ul>

        <div class="toolbar">
            <label for="sort">Sắp xếp:</label>
            <select id="sort">
                <option value="desc">Số tiền giảm dần</option>
                <option value="asc">Số tiền tăng dần</option>
            </select>

            <label for="min">Tiền tối thiểu:</label>
            <input type="number" id="min" value="0" min="0" style="width:110px">

            <button id="btnTai">Gọi API</button>
        </div>

        <div id="status" class="status"></div>

        <table>
            <thead>
                <tr>
                    <th>Hạng</th>
                    <th>Họ tên</th>
                    <th>Số tiền</th>
                    <th>Xếp loại</th>
                </tr>
            </thead>
            <tbody id="bang"></tbody>
        </table>

        <div id="stats" class="stats" style="display:none"></div>
    </div>

    <script>
        const bang = document.getElementById('bang');
        const status = document.getElementById('status');
        const stats = document.getElementById('stats');

        function taoO(text) {
            const td = document.createElement('td');
            td.textContent = text;
            return td;
        }

        async function taiDuLieu() {
            const sort = document.getElementById('sort').value;
            const min = document.getElementById('min').value || 0;

            status.className = 'status';
            status.textContent = 'Đang tải dữ liệu từ API...';
            bang.innerHTML = '';
            stats.style.display = 'none';

            try {
                const url = '/api/dssv?sort=' + encodeURIComponent(sort) + '&min=' + encodeURIComponent(min);
                const res = await fetch(url);
                if (!res.ok) {
                    throw new Error('HTTP ' + res.status);
                }

                const data = await res.json();
                if (data.ok !== 1) {
                    throw new Error(data.msg || 'API trả về lỗi');
                }

                data.dssv.forEach(function (sv) {
                    const tr = document.createElement('tr');
                    tr.appendChild(taoO(sv.rank));
                    tr.appendChild(taoO(sv.name));
                    tr.appendChild(taoO(sv.money));
                    tr.appendChild(taoO(sv.level));
                    bang.appendChild(tr);
                });

                status.textContent = 'Kết quả: ' + data.msg;
                stats.style.display = 'block';
                stats.textContent = 'Thống kê - Số lượng: ' + data.thongke.so_luong +
                    ' | Tổng tiền: ' + data.thongke.tong +
                    ' | Trung bình: ' + data.thongke.trung_binh;
            } catch (err) {
                status.className = 'status error';
                status.textContent = 'Lỗi gọi API: ' + err.message;
            }
        }

        document.getElementById('btnTai').addEventListener('click', taiDuLieu);
        taiDuLieu();
    </script>
</body>
</html>
```

![Soạn mã nguồn HTML và JavaScript gọi API](images/soan-ma-nguon-html-va-javascript-goi-api.png)

> File HTML được Nginx đọc trực tiếp từ thư mục gắn vào container nên **không cần khởi động lại** container, chỉ cần tải lại trang (Ctrl + F5).

---

## Bước 7. Kiểm tra kết quả qua tên miền thật

### 7.1. Gọi trực tiếp API trên trình duyệt

- Truy cập `https://web2.vantaik59.click/api/dssv` để xem dữ liệu JSON.

![Kết quả JSON của API trên tên miền thật](images/ket-qua-json-cua-api-tren-ten-mien-that.png)

- Truy cập `https://web2.vantaik59.click/api/dssv?sort=asc&min=100` để kiểm tra các tham số.

![Kết quả JSON của API khi truyền tham số sort và min](images/ket-qua-json-cua-api-khi-truyen-tham-so-sort-va-min.png)

### 7.2. Giao diện website gọi API

- Truy cập `https://web2.vantaik59.click`, nhấn **Ctrl + F5** để tải lại trang.

![Website số 2 hiển thị dữ liệu lấy từ API](images/website-so-2-hien-thi-du-lieu-lay-tu-api.png)

- Chọn **Số tiền tăng dần**, nhập tiền tối thiểu `100`, bấm **Gọi API** để thử các tham số.

![Website số 2 hiển thị dữ liệu sau khi lọc và sắp xếp tăng dần](images/website-so-2-hien-thi-du-lieu-sau-khi-loc-va-sap-xep-tang-dan.png)

### 7.3. Kiểm tra không có lỗi CORS và Mixed Content

- Nhấn **F12**, mở tab **Network**, tải lại trang và chọn request `dssv?...`: trạng thái phải là **200**.

![Tab Network hiển thị request API trạng thái 200](images/tab-network-hien-thi-request-api-trang-thai-200.png)

- Mở tab **Console**: không có thông báo lỗi CORS hoặc Mixed Content.

![Tab Console không có lỗi CORS và Mixed Content](images/tab-console-khong-co-loi-cors-va-mixed-content.png)

### 7.4. Kiểm tra log Nginx

```bash
docker compose exec nginx tail -n 10 /var/log/nginx/web2.access.log
```

![Log truy cập Nginx ghi nhận request tới API](images/log-truy-cap-nginx-ghi-nhan-request-toi-api.png)

---

## TỔNG KẾT VÀ BÀI HỌC KINH NGHIỆM – BÀI TẬP 2

### Kết quả đạt được

- Xây dựng được RESTful API bằng Node-RED với bộ ba node `http in`, `function`, `http response`, có thuật toán lọc, sắp xếp, xếp hạng, phân loại và thống kê.

- Cấu hình Nginx reverse proxy (`location` + `proxy_pass`) để chuyển yêu cầu từ client tới Node-RED.

- Frontend dùng `fetch` API gọi API và hiển thị kết quả dạng bảng trực quan, không lỗi CORS hay Mixed Content.

### Các lỗi kỹ thuật thường gặp, cách khắc phục và kiến thức rút ra

- **Gọi API trả về `Cannot GET /api/dssv` (404):**

  - Nguyên nhân: Chưa bấm **Deploy** trong Node-RED, hoặc URL trong node `http in` sai (thiếu dấu `/`).

  - Khắc phục: Kiểm tra lại URL là `/api/dssv`, bấm **Deploy** và thử lại bằng `curl`.

- **Lỗi `502 Bad Gateway` khi gọi API qua Nginx:**

  - Nguyên nhân: Nginx không kết nối được tới Node-RED do sai tên service trong `proxy_pass` hoặc container Node-RED chưa chạy.

  - Khắc phục: Dùng đúng `nodered:1880`, kiểm tra bằng `docker compose ps`.

- **Lỗi CORS trên trình duyệt:**

  - Nguyên nhân: Trang web gọi API sang tên miền hoặc port khác (ví dụ `http://IP:1880/api/dssv`).

  - Khắc phục: Gọi API bằng đường dẫn tương đối `/api/dssv` để cùng nguồn gốc (same-origin) thông qua Nginx reverse proxy; đồng thời thêm header `Access-Control-Allow-Origin`.

- **Lỗi Mixed Content:**

  - Nguyên nhân: Trang chạy HTTPS (Cloudflare) nhưng JavaScript gọi API bằng địa chỉ `http://`.

  - Khắc phục: Không dùng địa chỉ tuyệt đối `http://`, chỉ dùng đường dẫn tương đối.

- **Tiếng Việt trong JSON bị lỗi font:**

  - Nguyên nhân: Thiếu header `Content-Type` có `charset=utf-8`.

  - Khắc phục: Thêm header `Content-Type: application/json; charset=utf-8` trong node `http response`.

- **Sửa HTML nhưng trình duyệt không cập nhật:**

  - Nguyên nhân: Trình duyệt hoặc Cloudflare lưu bộ nhớ đệm (cache).

  - Khắc phục: Nhấn `Ctrl + F5`, hoặc mở bằng cửa sổ ẩn danh.

### Kiến thức rút ra

- Node-RED cho phép dựng nhanh một API bằng mô hình lập trình theo luồng (flow-based) với rất ít mã.

- Reverse proxy giúp gom giao diện và API về cùng một tên miền, tránh được lỗi CORS và Mixed Content một cách an toàn.

- Cần phân biệt rõ nơi lỗi phát sinh (Node-RED, Nginx, Cloudflare hay trình duyệt) bằng cách kiểm thử theo từng tầng: `curl` trực tiếp Node-RED → `curl` qua Nginx → trình duyệt qua tên miền thật.

- Thiết kế API có tham số (`sort`, `min`) và dữ liệu phản hồi thống nhất (`ok`, `msg`, dữ liệu) giúp frontend dễ xử lý lỗi và hiển thị.

---

## KẾT LUẬN CHUNG

Qua bài tập lớn, em đã hoàn thành việc xây dựng hạ tầng máy chủ trên máy ảo Linux bằng VMware, triển khai các dịch vụ bằng Docker Compose, công khai website ra Internet bằng Cloudflare Tunnel với tên miền thật `vantaik59.click`, đồng thời xây dựng và tích hợp thành công dịch vụ API bằng Node-RED với giao diện Frontend sử dụng `fetch`.

**Sinh viên thực hiện:** Hoàng Văn Tài – K235480106062 – Lớp K59.KTP
