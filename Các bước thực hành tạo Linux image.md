## &#x09;    Các bước thực hành tạo Linux image bằng Buildroot cho QEMU



Hãy mở Terminal trên Ubuntu và làm theo các bước sau nhé:



Bước 1: Cài đặt các gói phần mềm cần thiết (Dependencies)

Buildroot cần một số công cụ có sẵn để có thể biên dịch mã nguồn. Chạy lệnh sau để cài đặt:

&#x09;	sudo apt-get update

&#x09;	sudo apt-get install -y build-essential libncurses5-dev libncursesw5-dev \\

&#x09;	bc git wget python3 unzip cvs subversion rsync



Bước 2: Tải Buildroot về máy

Chúng ta sẽ tải phiên bản ổn định (Stable) mới nhất.

&#x09;	wget https://buildroot.org/downloads/buildroot-2023.11.1.tar.gz

&#x09;	tar -zxvf buildroot-2023.11.1.tar.gz

&#x09;	cd buildroot-2023.11.1



Bước 3: Cấu hình hệ thống cho QEMU

Buildroot rất thông minh, nó có sẵn các cấu hình mẫu (defconfig) cho nhiều loại thiết bị, bao gồm cả QEMU. Ở đây ta chọn kiến trúc x86\_64 (phổ biến nhất, dễ chạy nhất trên PC).

&#x09;	make qemu\_x86\_64\_defconfig

Lệnh này sẽ thiết lập cấu hình mặc định để Buildroot biết nó cần build Kernel và Filesystem phù hợp cho máy ảo QEMU kiến trúc x86\_64.



Bước 4: Bắt đầu biên dịch (Build)

Bạn chỉ cần gõ lệnh: make

Quá trình này sẽ mất rất nhiều thời gian (có thể từ 30 phút đến vài tiếng đồng hồ tùy thuộc vào cấu hình máy tính của bạn và tốc độ mạng). Buildroot sẽ phải tải toàn bộ mã nguồn của Linux Kernel, gcc, các thư viện từ internet về và tự động biên dịch từ đầu.











================================= Sau khi tải xong:

Bây giờ, chúng ta sẽ đưa Linux Image chạy thử trên QEMU. Bạn làm theo các bước sau:



Bước 1: Cài đặt phần mềm giả lập QEMU trên Ubuntu

Trở lại terminal của Ubuntu, bạn cần cài đặt gói QEMU dành cho kiến trúc x86 bằng lệnh sau (nếu máy hỏi mật khẩu thì bạn nhập vào nhé):

&#x09;	sudo apt-get update

&#x09;	sudo apt-get install -y qemu-system-x86



Bước 2: Di chuyển vào thư mục chứa thành quả

Buildroot đã xuất tất cả các file hệ điều hành vừa tạo ra vào thư mục output/images/. Bạn gõ lệnh sau để đi vào thư mục đó:

&#x09;	cd output/images/

(Nếu bạn gõ ls ở đây, bạn sẽ thấy các file như bzImage - chính là nhân Linux Kernel, và rootfs.ext2 - chính là ổ cứng ảo chứa hệ điều hành của bạn).



Bước 3: Khởi động hệ điều hành Linux của bạn!

Buildroot đã chu đáo tạo sẵn một file tên là start-qemu.sh. Nhiệm vụ của bạn chỉ là gọi nó ra chạy:

&#x09;	./start-qemu.sh



Bước 4: Trải nghiệm hệ thống

Lúc này, trên terminal của bạn sẽ hiện ra rất nhiều dòng chữ chạy liên tục (đó là quá trình boot của Kernel do chính bạn biên dịch!).

Khi hệ thống chạy xong, nó sẽ dừng lại ở dòng chữ yêu cầu đăng nhập: buildroot login:



* Tên đăng nhập (User): Bạn gõ root và ấn Enter.



* Mật khẩu (Password): Mặc định Buildroot không cài mật khẩu, nên bạn sẽ vào thẳng hệ thống luôn!



Xin chúc mừng! Bạn đang đứng bên trong một hệ điều hành Linux siêu nhỏ nhúng hoàn toàn mới do chính tay bạn tạo ra. Bạn có thể gõ thử các lệnh Linux cơ bản như ls, pwd, uname -a (để xem thông tin kernel), free -m (xem RAM)... để kiểm tra.



Bước 5: Cách tắt máy ảo đúng cách

Vì đây là một hệ điều hành hoàn chỉnh, bạn không nên đóng thẳng cửa sổ terminal. Để tắt máy ảo QEMU này an toàn, bạn hãy gõ lệnh: poweroff

