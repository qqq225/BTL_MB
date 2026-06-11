# BTL_MB
# MÔN HỌC: PHÁT TRIỂN ỨNG DỤNG TRÊN THIẾT BỊ DI ĐỘNG - TEE0419 <br>
## BÀI TẬP LỚN:<br>
I. Viết phần mềm trên công cụ Mit App inventor:<br>
   - Khởi tạo dự án:<br>
   <img width="1911" height="999" alt="image" src="https://github.com/user-attachments/assets/18a4802e-5bc3-4600-88d7-35ff845fb435" /><br>
- Thêm 2 Screen:<br>
  <img width="287" height="277" alt="image" src="https://github.com/user-attachments/assets/ef299620-000d-4e76-ad7a-b3caefe8629c" /><br>
- Cấu hình Screen1 bằng giao diện đồ họa: about về bản thân+nút gọi sang 2 screen còn lại<br>
  + Sử dụng các thanh công cụ trong User Interface để cấu hình giao diện:<br>
  + Kéo thanh label vào màn hình và sử đổi phần text trong cột Properties thành nôi dung muốn hiển thị<br>

  + Kéo 2 button để thực hiện chuyển hướng sang các screen còn lại:<br>
   <img width="1637" height="916" alt="image" src="https://github.com/user-attachments/assets/4fb858f6-ea5c-4f45-b871-6868b5bbecc8" />
<br>

- Cấu hình Screen2 bằng giao diện đồ họa( giải bài toán đơn giản)<br>
  + Tiếp tục sử dụng các thanh label để hiển thị, button để thực hiện tính toán, textbox để nhập giá trị<br>
  <img width="1908" height="936" alt="image" src="https://github.com/user-attachments/assets/7507e778-3c47-4821-b402-ae02302d55fa" /><br>

- Cấu hình Screen3 bằng giao diện đồ họa( truy cập webview có sẵn)<br>
  + Thêm công cụ web view vào screen3<br>
  + Dán url trang web vào HomeUrl<br>
    <img width="1914" height="995" alt="image" src="https://github.com/user-attachments/assets/78ae8cbc-aaa8-42de-b0b7-d9739ec5b654" /><br>
   <img width="1683" height="938" alt="image" src="https://github.com/user-attachments/assets/533c5cf6-f2f2-4997-b13b-7e1c0be56a80" />



- Cấu hình Screen1 bằng block để xử lí logic:<br>
  + Chọn 2 khối điều kiện When button click do open another screen:<br>
    <img width="565" height="206" alt="image" src="https://github.com/user-attachments/assets/0087705a-20ac-4543-93aa-21d5083ab194" /><br>
- Cấu hình Screen2 bằng block:<br>
<img width="749" height="186" alt="image" src="https://github.com/user-attachments/assets/60acaf20-d7ac-47b3-a096-475a50cc6d47" />
<br>

  - Screen3 không cần cấu hình gì thêm vì đã thêm url rồi<br>
 
  - Kết nối tới Mitt App APK trêm điện thoại để test:<br>
    
     <img width="870" height="1883" alt="image" src="https://github.com/user-attachments/assets/055e7863-3c2a-4476-a859-47aa4e4a29c7" />
<br>
<img width="870" height="1883" alt="image" src="https://github.com/user-attachments/assets/d9665400-77bd-49d0-8a5b-2e47dc769b72" />
<br>
<img width="870" height="1883" alt="image" src="https://github.com/user-attachments/assets/bbcaf9bf-5c62-47c0-819a-1c2568b7a1bc" />
<br>

  - Bản chất của việc kéo thả Block<br>

Trong MIT App Inventor, lập trình được thực hiện bằng cách kéo và ghép các khối lệnh (Blocks) thay vì viết mã nguồn bằng ngôn ngữ lập trình. Mỗi block đại diện cho một câu lệnh, điều kiện, phép toán hoặc sự kiện. Khi ghép các block lại với nhau, ta tạo thành logic hoạt động của chương trình.<br>

a. Ưu điểm so với viết code<br>
- Dễ học và dễ sử dụng cho người mới bắt đầu.<br>
- Hạn chế lỗi cú pháp vì các block chỉ ghép được theo cấu trúc hợp lệ.<br>
- Trực quan, dễ quan sát luồng xử lý của chương trình.<br>
- Tăng tốc độ phát triển các ứng dụng đơn giản.<br>
- Phù hợp cho việc học tư duy lập trình và phát triển ứng dụng nhanh.<br>
b. Nhược điểm<br>
- Khó xây dựng các ứng dụng lớn và phức tạp.<br>
- Khi chương trình nhiều chức năng, số lượng block lớn sẽ gây rối và khó quản lý.<br>
- Ít linh hoạt hơn so với các ngôn ngữ lập trình truyền thống như Java, Python, Kotlin.<br>
- Khả năng tối ưu và mở rộng bị hạn chế.<br>
- Khó tích hợp các thư viện hoặc chức năng nâng cao.<br>
                  
II. Viết app sử dụng Android Studio<br>
   # 1. AndroidManifest.xml là gì?<br>

`AndroidManifest.xml` là file cấu hình trung tâm của ứng dụng Android.<br>

Nó dùng để mô tả:<br>

- Tên package của ứng dụng.<br>
- Các Activity, Service, Broadcast Receiver.<br>
- Các quyền (Permission) ứng dụng cần sử dụng.<br>
- Phiên bản Android hỗ trợ.<br>
- Icon, Theme, Launcher Activity,...<br>

## Khai báo quyền<br>

Ví dụ quyền Internet:<br>

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

Ví dụ quyền vị trí:<br>

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
```

## Mục đích<br>

Android sử dụng Manifest để:<br>

- Xác định cấu trúc ứng dụng.<br>
- Kiểm soát bảo mật.<br>
- Cấp phát quyền truy cập tài nguyên hệ thống.<br>


# 2. Vòng đời của Activity Android<br>

```text
onCreate()
↓
onStart()
↓
onResume()
↓
(Ứng dụng hoạt động)

↓
onPause()
↓
onStop()

↓
onRestart()
↓
onStart()
↓
onResume()

hoặc

onDestroy()
```

## Ý nghĩa các hàm<br>

### onCreate()<br>

Được gọi khi Activity được tạo lần đầu.<br>

Thường dùng để:<br>

- Nạp giao diện.<br>
- Khởi tạo biến.<br>
- Khởi tạo dữ liệu.<br>

### onStart()<br>

Activity bắt đầu hiển thị.<br>

### onResume()<br>

Activity ở trạng thái tương tác với người dùng.<br>

### onPause()<br>

Activity bị che một phần hoặc mất focus.<br>

### onStop()<br>

Activity không còn hiển thị.<br>

### onDestroy()<br>

Activity bị hủy hoàn toàn.<br>

# 3. Tại sao Android Studio sinh sẵn hàm onCreate()?<br>

Android Framework tự động gọi `onCreate()` khi Activity được tạo.<br>

Do hầu hết ứng dụng đều cần:<br>

- Nạp giao diện.<br>
- Khởi tạo dữ liệu.<br>

nên Android Studio tạo sẵn:<br>

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
}
```
# 4. Kiểm tra quyền trong Android<br>

Từ Android 6.0 trở lên phải kiểm tra Runtime Permission.<br>

Ví dụ kiểm tra quyền Camera:<br>

```java
if (ContextCompat.checkSelfPermission(
        this,
        Manifest.permission.CAMERA)
        != PackageManager.PERMISSION_GRANTED) {

    ActivityCompat.requestPermissions(
            this,
            new String[]{Manifest.permission.CAMERA},
            100);
}
```

## Ý nghĩa<br>

### checkSelfPermission()<br>

Kiểm tra ứng dụng đã được cấp quyền hay chưa.<br>

### requestPermissions()<br>

Hiển thị hộp thoại yêu cầu người dùng cấp quyền.<br>


# 5. Giao diện Android<br>

Giao diện được mô tả bằng file XML nằm trong:<br>

```text
res/layout
```

Ví dụ:<br>

```xml
<TextView
    android:id="@+id/txtName"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"/>
```

# 6. Tránh Hardcode Text<br>

Không nên:<br>

```xml
android:text="Xin chào"
```

Nên lưu trong:<br>

```text
res/values/strings.xml
```

Ví dụ:<br>

```xml
<string name="hello">Xin chào</string>
```

Sử dụng:<br>

```xml
android:text="@string/hello"
```

# 7. Cú pháp tham chiếu tài nguyên<br>

## String<br>

```xml
@string/hello
```

## Color<br>

```xml
@color/primary
```

## Drawable<br>

```xml
@drawable/logo
```

## Dimension<br>

```xml
@dimen/text_size
```

# 8. Ưu điểm của việc tham chiếu tài nguyên<br>

- Dễ bảo trì.<br>
- Tránh lặp dữ liệu.<br>
- Hỗ trợ đa ngôn ngữ.<br>
- Hỗ trợ nhiều giao diện.<br>
- Dễ thay đổi nội dung tập trung.<br>

# 9. Android tự động chọn tài nguyên theo Language, Location, Theme<br>

Ví dụ:<br>

```text
values/
values-vi/
values-en/
```

Android sẽ tự động chọn:<br>

- values-vi → khi máy dùng tiếng Việt.<br>
- values-en → khi máy dùng tiếng Anh.<br>

Ví dụ Dark Mode:<br>

```text
values/
values-night/
```

Android sẽ tự động chọn giao diện phù hợp.<br>


# 10. Lợi ích của việc tự động chọn tài nguyên<br>

Ứng dụng có thể:<br>

- Tự đổi ngôn ngữ.<br>
- Tự đổi giao diện sáng/tối.<br>
- Tự thay đổi tài nguyên theo cấu hình thiết bị.<br>
- Hỗ trợ quốc tế hóa (Internationalization).<br>

# 11. Đối tượng chứa (Layout Container)<br>

Layout là đối tượng dùng để chứa và sắp xếp các View con.<br>

Ví dụ:<br>

- LinearLayout<br>
- RelativeLayout<br>
- ConstraintLayout<br>
- FrameLayout<br>

# 12. LinearLayout<br>

## Sắp xếp theo chiều dọc<br>

```xml
android:orientation="vertical"
```

Ví dụ:<br>

```text
Button
TextView
EditText
```

## Sắp xếp theo chiều ngang<br>

```xml
android:orientation="horizontal"
```

Ví dụ:<br>

```text
Button Button Button
```

# 13. Gravity<br>

Gravity quy định vị trí hiển thị của các View bên trong Layout.<br>

Ví dụ:<br>

```xml
android:gravity="center"
```

Các giá trị phổ biến:<br>

```text
center
left
right
top
bottom
center_horizontal
center_vertical
```

# 14. Code tương tác với Layout<br>

Ví dụ lấy TextView:<br>

```java
TextView txt = findViewById(R.id.txtName);
```

Hiển thị nội dung:<br>

```java
txt.setText(R.string.hello);
```

# 15. Tại sao dùng R.string thay vì Hardcode?<br>

Không nên:<br>

```java
txt.setText("Xin chào");
```

Nên:<br>

```java
txt.setText(R.string.hello);
```

Vì Android sẽ tự động lấy:<br>

- Ngôn ngữ phù hợp.<br>
- Theme phù hợp.<br>
- Tài nguyên phù hợp với thiết bị.<br>


# 16. Event là gì?<br>

Event là các sự kiện do người dùng tác động vào ứng dụng.<br>

Ví dụ:<br>

- Click Button.<br>
- Click TextView.<br>
- Chạm màn hình.<br>
- Nhập dữ liệu.<br>
- Vuốt màn hình.<br>


# 17. Layout cần làm gì để xử lý Event?<br>

Cần khai báo ID cho View:<br>

```xml
<Button
    android:id="@+id/btnSubmit"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"/>
```

Sau đó code Java có thể truy cập View bằng:<br>

```java
findViewById(R.id.btnSubmit);
```

# 18. Xử lý Event - Cách 1: Listener trong Java<br>

```java
Button btn = findViewById(R.id.btnSubmit);

btn.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        // xử lý sự kiện
    }
});
```

## Ưu điểm<br>

- Phổ biến nhất.<br>
- Dễ quản lý.<br>
- Phù hợp dự án lớn.<br>

# 19. Xử lý Event - Cách 2: Khai báo trực tiếp trong XML<br>

## XML<br>

```xml
<Button
    android:onClick="submitData"/>
```

## Java<br>

```java
public void submitData(View view) {
    // xử lý sự kiện
}
```

## Ưu điểm<br>

- Viết nhanh.<br>
- Phù hợp ứng dụng nhỏ.<br>

## Nhược điểm<br>

- Khó quản lý khi dự án lớn.<br>
- Không linh hoạt bằng Listener.<br>
     trong app có các thư mục đặc biệt: Assets<br>
     khi sử dụng Window Explorer để copy các files + folder vào trong Assets<br>
     thì khi compiler: mọi file này đều đi theo app, nằm trong app<br>
     trong app có thể truy cập được đến các file này<br>
     cú pháp truy cập vào là gì?<br>
     lợi ích của việc app có sẵn các files (offline cũng có)?<br>
     ứng dụng: app hướng dẫn việc X<br>


III. Cài đặt app:<br>
1. App1:<br>
- Vấn đề đặt ra<br>
- Sinh viên cần tra cứu nhanh thông tin giảng viên như:<br>
+ Họ tên<br>
+ Chức vụ<br>
+ Học vị<br>
+ Email<br>
- Thay vì phải truy cập website mỗi lần, ứng dụng sẽ lưu sẵn dữ liệu trong Assets và hiển thị trực tiếp.<br>

- Bước 1: Chuẩn bị dữ liệu trong Assets<br>
  + Tạo folder assets:<br>
    <img width="958" height="675" alt="image" src="https://github.com/user-attachments/assets/afc72dd5-d97f-485f-b5a7-2f1217d84f43" /><br>
+ Thêm dữ liệu vào assets:<br>
  <img width="955" height="865" alt="image" src="https://github.com/user-attachments/assets/9abec52a-f083-47f9-907a-568e9b37a418" /><br>
- Bước 2: Thiết kế giao diện (UI):<br>
  + Code cho giao diện trang chủ:<br>
    <img width="845" height="834" alt="image" src="https://github.com/user-attachments/assets/09c8a1b4-8ce6-4217-a810-18bfad62a062" /><br>
   + Code giao diện cho từng dòng món ăn:
     <img width="885" height="943" alt="image" src="https://github.com/user-attachments/assets/6939fb33-41fb-44a9-a4c6-eff6dddd8f61" />

- Bước 3: Viết Logic xử lý (Java):<br>
  + Tạo Model đại diện dữ liệu: Food.java<br>
    <img width="843" height="841" alt="image" src="https://github.com/user-attachments/assets/cac19f96-c474-4608-8d62-4799dbb9fca5" /><br>
   + Tạo Adapter để đổ dữ liệu vào giao diện:<br>
     <img width="843" height="897" alt="image" src="https://github.com/user-attachments/assets/6e662e87-8a3e-43ee-8418-7f2c53430a58" /><br>

   + Xử lý chính tại MainActivity.java:<br>
     <img width="913" height="594" alt="image" src="https://github.com/user-attachments/assets/c7e8c422-569b-4fda-b540-b1467e1a1dfb" /><br>

- Bước 4: Kết nối tới điện thoại hoặc máy ảo và kiểm thử:
<br>
  + Giao diện chính đã có đầy đủ dữ liệu từ assets:<br>
    <img width="1601" height="904" alt="image" src="https://github.com/user-attachments/assets/f1e3e344-cb26-4823-98ae-9ae566bd82cd" /><br>

2. App2:<br>
- Bước 1: Khởi tạo dự án mới:<br>
  <img width="982" height="797" alt="image" src="https://github.com/user-attachments/assets/749dd4e7-beb2-4e19-bc8a-39cafe0e4848" /><br>

- Bước 2: Cấp quyền Internet (AndroidManifest.xml)<br>
   <img width="895" height="687" alt="image" src="https://github.com/user-attachments/assets/93e7d885-d1a5-4d2a-883f-f59f93f6362a" /><br>

- Bước 3: Thiết kế Giao diện (XML):<br>
  1. Activity 1: Giới thiệu bản thân (activity_main.xml)<br>
     Giao diện gồm thông tin cá nhân và 2 nút để chuyển sang Activity 2 và Activity 3.<br>
  <img width="845" height="551" alt="image" src="https://github.com/user-attachments/assets/d0bfa72c-7fc8-4a83-be79-6bce101aaafe" />
<br>

   2. Activity 2: Giải toán + Gọi API (activity_math.xml)<br>
      Click chuột phải vào thư mục layout --> New --> Layout Resource File--> Đặt tên là activity_math.<br>
<img width="412" height="284" alt="image" src="https://github.com/user-attachments/assets/6c18aef4-5f7f-46f2-a36b-affb35b24190" /><br>
<img width="888" height="763" alt="image" src="https://github.com/user-attachments/assets/f4d30634-b7cd-47ae-b440-16328b3ac64f" /><br>
   3. Activity 3: WebView hiển thị trang web (activity_web.xml):<br>
      <img width="827" height="451" alt="image" src="https://github.com/user-attachments/assets/6ec97fa6-b2ba-4d01-a886-51acb157e7eb" /><br>

- Bước 4: Viết Logic xử lý (Java):<br>
  1. MainActivity.java (Điều hướng):<br>
     <img width="860" height="594" alt="image" src="https://github.com/user-attachments/assets/7c97cfd6-b411-4d73-bf76-41c2ce32321a" /><br>
2. MathActivity.java:<br>
   <img width="864" height="598" alt="image" src="https://github.com/user-attachments/assets/a11d2ea9-e924-47f1-93ac-ed9575e24953" /><br>
3. WebActivity.java (WebView truy cập URL định danh mã sinh viên)<br>
  <img width="1356" height="978" alt="image" src="https://github.com/user-attachments/assets/0d0ed073-5471-42d5-8993-f0497500ad61" />
<br>

- Bước 5: Khai báo Activity mới trong AndroidManifest.xml<br>
<img width="854" height="801" alt="image" src="https://github.com/user-attachments/assets/df3105d3-80b0-4203-a7ca-40ea9f9f764c" /><br>

- Bước 6: Tiến hành build và kiểm thử<br>
  
+ Acivity1:<br>
<img width="552" height="849" alt="image" src="https://github.com/user-attachments/assets/bd4492fe-b2f3-4493-addb-cd090517c05a" />
<br>

+ Activity2:<br>
  
<img width="559" height="995" alt="image" src="https://github.com/user-attachments/assets/8802d132-76f3-419c-93d9-475bd11ca3aa" />
<br>

+ Activity3:<br>
  <img width="559" height="666" alt="image" src="https://github.com/user-attachments/assets/6fa11afc-96e8-40bf-a265-dd8dc32e4376" />
<br>

