Mysql Best Practices
- sử dụng EXPLAIN để nhìn dc mysql đang làm gì với câu truy vấn
- tránh select *
- nên sử dụng NOT NULL thay vì NULL
- không nên sử dụng các hàm không xác định(NOW(), RAND(), ...) vì cache sql sẽ không hoạt động
- không nên sử dụng các hàm không xác định(NOW(), RAND(), ...) trên các cột được đánh index
- với mục đích kiểm tra tồn tại thì nên sử dụng limit 1 thay vì duyệt hết data
- đánh index
	+ tìm kiếm
	+ WHERE, ORDER BY, GROUP BY, and JOIN
- các cột join với nhau cần phải cùng loại
- các bảng nên có PRIMARY KEY, VARCHAR sử dụng làm khóa chính thì sẽ chậm hơn
- nếu trường chỉ có vài giá trị chữ cố định thì nên sử dụng ENUM thay cho VARCHAR
- lưu IP dưới dạng UNSIGNED INT thay vì VARCHAR(15) 
	+ mysql : sử dụng INET_ATON(), INET_NTOA()
	+ php: sử dụng ip2long(), long2ip()
- bảng có độ dài cố định sẽ query nhanh hơn
- những cột ít được update hay truy vấn thì nên đặt ra 1 bảng riêng => bảng nhỏ hoạt động nhanh hơn
- những cột được update nhiều thường xuyên thì nên đặt ra bảng riêng => update sẽ khiến bộ đệm truy vấn ở bảng bị xóa
- tách các truy vấn DELETE hoặc INSERT lớn
- bảng ít dữ liệu thì nên đặt khóa chính là TINYINT hoặc SMALLINT hoặc MEDIUMINT thay vì INT
- cột chỉ lưu ngày tháng năm thì sử dụng DATE thay vì DATETIME
- nên sử dụng format YYYY-MM-DD hoặc định dạng ISO phù hợp cho cột DATETIME, DATE
- sử dụng lưu trữ kí tự đơn thì dùng CHAR(1) thay VARCHAR(1)
- sử dụng EXISTS sẽ nhanh hơn count(*) > 0
- Thứ tự thực hiện sql 
```
	FROM
	JOIN (with ON clause)
	WHERE
	GROUP BY
	HAVING (optional)
	SELECT
	DISTINCT (optional)
	ORDER BY
	LIMIT/OFFSET (optional)
```

NOTE
- https://www.sqlshack.com/how-to-update-from-a-select-statement-in-sql-server/
