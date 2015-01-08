HƯỚNG DẪN TẠO FORM NHẬP DỮ LIỆU CHO DANH MỤC.	

 

3.	Các quy tắc sử dụng trên layout:
a.	Trình bày Form dạng table (với CSS3) sử dụng class=”hrp-form-grid”.
b.	Phân phối các cột dạng table dùng “style=’-ms-grid-columns: auto 1fr’.

Ví dụ: 3 cột: style=’-ms-grid-columns:100px auto 1fr’. Có nghĩa là table có 3 cột cột đầu cố định 100 pixel, cột 2 tự động canh theo nội dung của cell, cột cuối cùng tự động canh lại lại cho đến hết form.
c.	Tạo dòng: class là “lv-row-{số thứ tự}”. Ví dụ <div class=’lv-row-5’>Dòng số 5</div>
d.	Tạo cột: class là “lv-column-{số thứ tự}”. Ví dụ <div class=’lv-column-3’>cột số 3</div>
e.	Đặt label:
i.	Class mặc định là “form-edit-label”
ii.	Label cho các field bắt buộc nhập đặt them class “lv-require”.
iii.	Language Resource : {{$$$res}}  giống như Portal đang làm. Riên với các Form được generate tự động thì dùng $parent.$$$res để khi đồng bộ language hệ thống sẽ đồng bộ đúng form.


f.	Các control nhập dữ liệu cho Form:
i.	Textbox:

<input type=”text” class=”k-textbox [lv-require] ” [ng-model={Data model field}] [maxlen={chiều dài dữ liệu} />

ii.	Date picker:
<div class="form-edit-text-field [lv-require]" template="date" [ng-model="???"]></div>

iii.	Numeric input:
<div class="form-edit-text-field [lv-require]" template="number" [ng-model=”???"]></div>

iv.	Checkbox:
<div class="[lv-require]" template="check" [ng-model=”???"] [label-on="{Nội dung hiển thị khi check}"] [label-on="{Nội dung hiển thị khi uncheck}"] ></div>
