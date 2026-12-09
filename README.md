# Bài 1: Mount S3 về máy cá nhân

**Họ tên:** Nguyễn Thị Thu Hà

## 1. Mục tiêu
Mount một storage từ AWS về máy cá nhân để khi thả file (`abc.txt`) vào thư mục mount ở local thì file được upload lên bucket phía AWS.

```
Before:  aws_folder: <empty>   <->   local_folder: <empty>
After:   local_folder: abc.txt  <->  aws_folder: abc.txt
```

## 2. Storage nào mount được? S3 có được không?
**S3 mount được.** S3 là object storage nên cần công cụ trung gian giả lập thành ổ đĩa:

| Công cụ | Nền tảng | Ghi chú |
|---|---|---|
| **rclone mount** | Windows / macOS / Linux | Dùng trong bài (Windows cần WinFsp) |
| Mountpoint for Amazon S3 | Linux | Do AWS phát hành |
| s3fs-fuse | Linux / macOS | |
| EFS / FSx | Cần EC2 hoặc VPN | Không phù hợp với bài này |

## 3. Tình trạng tài khoản AWS
Đã đăng ký AWS (gói Free) nhưng bước **4/5 (xác minh số điện thoại bằng SMS)** báo lỗi *"Rất tiếc, đã xảy ra lỗi khi xử lý yêu cầu"* dù đã thử nhiều lần, nên chưa tạo được bucket S3 thật.

![AWS signup error](images/aws_error.png)

Để vẫn chứng minh cơ chế mount, bài dùng **server S3 chạy trên máy** (`rclone serve s3`). Server này dùng cùng giao thức S3 như AWS nên cấu hình và cách mount giống hệt AWS S3 thật (xem mục 6).

## 4. Các bước thực hiện
Môi trường: Windows 11, rclone v1.76.0, WinFsp.

**Bước 1.** Tạo bucket `aws-folder` và chạy server S3 (PowerShell cửa sổ 1):
```powershell
mkdir $HOME\s3data\aws-folder
rclone serve s3 $HOME\s3data --auth-key minioadmin,minioadmin --addr 127.0.0.1:9000
```
![S3 server](images/server.png)

**Bước 2.** Tạo remote và mount bucket thành ổ `X:` (PowerShell cửa sổ 2):
```powershell
rclone config create aws-demo s3 provider Other access_key_id minioadmin secret_access_key minioadmin endpoint http://127.0.0.1:9000
rclone ls aws-demo:aws-folder
rclone mount aws-demo:aws-folder X: --vfs-cache-mode writes
```
![Mount](images/mount.png)

> `minioadmin` chỉ là khóa demo chạy cục bộ, không phải khóa thật.

## 5. Kết quả
**Before:** ổ `X:` (local_folder) và bucket (aws_folder) đều trống.

![This PC](images/thispc.png)
![X: empty](images/x_empty.png)

**After:** copy `abc.txt` vào ổ `X:`, file xuất hiện ở bucket:
```powershell
PS> "hello aws" | Out-File $HOME\abc.txt
PS> copy $HOME\abc.txt X:\
PS> rclone ls aws-demo:aws-folder
       24 abc.txt
PS> dir $HOME\s3data\aws-folder
-a----   12/9/2026   3:16 PM    24   abc.txt
```
![After](images/after_terminal.png)

Cả `rclone ls` (hỏi qua giao thức S3) lẫn thư mục dữ liệu của bucket đều có `abc.txt`, chứng tỏ file thả vào thư mục mount ở local đã được upload lên storage S3.

## 6. Chuyển sang AWS S3 thật
Khi tài khoản AWS kích hoạt: tạo bucket, tạo IAM user (quyền `AmazonS3FullAccess`) và access key, rồi đổi remote, các bước còn lại giữ nguyên:
```powershell
rclone config create aws s3 provider AWS access_key_id <KEY> secret_access_key <SECRET> region ap-southeast-1
rclone mount aws:<ten-bucket> X: --vfs-cache-mode writes
```
