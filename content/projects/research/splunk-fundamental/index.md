---
title: Splunk Fundamentals 1
date: 2026-06-19T10:09:01+07:00
draft: false
showTableOfContents: true
category: Research
tools:
  - Splunk
feature: feature.jpg
---
![](projects/research/splunk-fundamental/feature.png)

## Tổng quan về Splunk 
Splunk là công cụ đơn giản hóa tác vụ thu thập, quản lý dữ liệu đầu ra từ ác hệ thống. Qua đó sàng lọc thông tin và ứng dụng vào trong các tác vụ quản trị doanh nghiệp, quản lý phần mềm, và bảo mật thông tin.
Splunk có thể tổng hợp, trích xuất và xử lý dữ liệu trong thời gian thực, qua đó tạo ra các đồ thị, cảnh báo và các biểu đồ.
### Các thành phần chính trong Splunk 

![](Pasted%20image%2020260619102309.png)
Splunk có 3 thành phần chính: Forwarder, Indexer và Search Head. Các thành phần này kết hợp với nhau để quản lý và phân tích dữ hiệu.
#### Splunk Forwarder 
Splunk Forwarder: là một ứng dụng nhẹ được cài đặt ở endpoint của hệ thống bị giám sát, nhiệm vụ chính của Forwarder là thu thập dữ liệu và gửi về hệ thống Splunk. Forwarder tiệu thụ ít tài nguyên nên không làm ảnh hưởng đến hiệu năng của hệ thống bị giám sát.
#### Splunk Indexer
Splunk Inderxer đóng vai trò chính trong việc xử lý các dữ liệu nhận được từ Forwarders. Nó phân tích và đưa dữ liệu vào các trường phân loại để thuận tiện cho việc phân tích và tìm kiếm dữ liệu sau này. Bao gồm raw data và các indexes (chỉ mục cho các raw data).
#### Search Head
Splunk Search Head là giao diện làm việc chính của Splunk, là nơi người dùng có thể tìm kiếm và phân tích dữ liệu đã qua xử lý của các Indexer. Các tìm kiếm sẽ được xử lý thông qua ngôn ngữ **SPL** (Seaarch Processing Language), công cụ truy vấn và trực quan hóa dữ liệu. Search Head gửi các yêu cầu truy vấn về cho các Indexers. Các đối tượng truy vấn có thể được tạo ra để trích xuất và biến đổi dữ liệu mà không làm thay đổi các dữ liệu gốc trong các index
![](Pasted%20image%2020260619104105.png)

### Các hình thức triển khai
#### Standalone/Single Server
![](Pasted%20image%2020260619110134.png)
- Tất cả chức năng gói trọn trong một instance duy nhất
- Áp dụng cho thử nghiệm, POC hoặc mục đích học tập
- Cấu hình mặc định khi vừa được cài đặt

#### Basic
![](Pasted%20image%2020260619110827.png)
Splunk server:
- Tương tự giống triển khai Standalone
- Phải cấu hình các Forwarders
Forwarders:
- Thu thập dữ liệu và gửi về máy chủ Splunk
- Cài đặt Forwarders ở các nguồn dữ liệu 
#### Multi-Instance
![](Pasted%20image%2020260619111021.png)
- Tăng hiệu năng tìm kiếm và đánh chỉ mục
- Search Heads và Indexers mục nằm trên nhiều thiết bị
#### Increasing Capacity
![](Pasted%20image%2020260619111452.png)
Thêm cụm Search Head:
- Đáp ứng như cầu cho nhiều người dùng hơn
- Cho phép người dùng tìm kiếm và chia sẻ tài nguyên
- Phân giải requests tìm kiếm trên bộ các indexers
Cụm Search Heads gồm ít nhất 3 Search Heads
#### Index Cluster
![](Pasted%20image%2020260619112231.png)
Cụm Index truyền thống:
- Ngăn chặn thất thoát dữ liệu
- Quản lý nhiều Indexers 
- Tự nhân bản dữ liệu
Cụm Index không tự tái tạo:
- Đơn giản hóa quản lý
- Không bổ trợ cho tính sẵn sàng và hồi phục dữ liệu
### Data Input
Quá trình xử lý dữ liệu của Splunk có thể được phân ra thành 3 giai đoạn chính:
![](Pasted%20image%2020260619113417.png)
- 1. Input phase: xử lý nguồn dữ liệu (thường là qua Forwaders)
	- Dữ liệu được mở và đọc
	- Dữ liệu được phân thành luồng và mọi cấu hình sẽ được áp dụng trên cả luồng
- 2. Parsing phase: được thực hiện bởi các Indexers (hoặc Heavy Forwaders: Forwarder kiêm xử lý dữ liệu thô để giảm tải cho Index)
	- Dữ liệu được phân ra thành các Events và xử lý nâng cao có thể được áp dụng
- 3. Indexing Phase: 
	- Dữ liệu sẽ được đưa vào tính toán lượng tiêu thụ (Licensce Meter) trước khi được nén và lưu vào phần cứng.
	- Sau khi được lưu, dữ liệu sẽ không thể bị thay đổi
#### Kiểu dữ liệu
- Splunk hỗ trợ rất nhiều kiểu dữ liệu khác nhau:
	- *Tệp tin và thư mục:* giám sát tệp tin và thư mục chứa tệp tin
	- *Network Data:* Giám sát port và dữ liệu mạng
	- *Script output*: Thực thi sciprt và dùng output làm nguồn vào dữ liệu
	- *Window logs:* Giám sát Event Logs của Window, AC, ...
	- *HTTP:* Giám sát HTTP
	- ...
- Có thể thêm nguồn input với 
	- Ứng dụng và Add-ons trên Splunkbase
	- Splunk Web
	- CLI
	- Chỉnh sửa `inputs.conf`
#### Quản lý metadata
- Khi Indexer xử lý nguồn dữ liệu, Splunk sẽ áp các giá trị metadata vào dữ liệu
	- Metadata được áp dụng trên toàn bộ nguồn dữ liệu
	- Splunk sẽ tự động áp dụng cấu hình mặc định
	- Có thể override cấu hình mặc định khi input hoặc sau khi input
	
|Metadata|Default|
|---|---|
|`source`| Địa chỉ của file được input, hostname:port, hoặc tên sciprt|
|`host`|Splunk hostname hoặc input instance (thường là forwader)|
|`sourcetype`|Dùng tên dữ liệu nếu Splunk không thể tự động phân loại|
|`index`| Mặc định là `main`|

### Thêm Input trên Splunk Web
Splunk admin có vài cách để thêm Input thông qua giao diện

- *Qua Add data trên dashboard*
![604](Pasted%20image%2020260619115533.png)

- *Thông qua Setting*
![](Pasted%20image%2020260715091115.png)

#### Giao diện Add data
![](Pasted%20image%2020260715092241.png)

- **Upload**: Tải lên file local, được lập chỉ mục 1 lần duy nhất. Dùng khi testing hoặc cho những data được tạo một lần và không bao giờ được update. Không tạo `inputs.conf`

- **Monitor**: Cung cấp khả năng giám sát một lần hoặc liên tục đối với các tệp, thư mục, sự kiện HTTP, cổng mạng, hoặc các tập lệnh thu thập dữ liệu nằm trên các hệ thống Splunk Enterprise. Tùy chọn này rất hữu ích cho việc thử nghiệm các đầu vào.


- **Forward**: Là nguồn đầu vào chính trong các môi trường sản xuất. Các máy từ xa sẽ thu thập và chuyển tiếp dữ liệu đến các indexers thông qua một cổng nhận (receiving port).
