<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📚 Wiki: MAX_PATH Limitation &amp; UNC Path Solution</h1>
<hr>
<h2>🔴 Vấn đề: File/Folder Có Tên Quá Dài</h2>
<h3><strong>Triệu chứng:</strong></h3>
<pre><code>Error: Could not find a part of the path 'System_Data.bk_20220315220932.zip.zip.zip...'
</code></pre>
<h3><strong>Nguyên nhân:</strong></h3>
<ul>
<li><strong>Windows giới hạn path ≤ 260 ký tự</strong> (MAX_PATH)</li>
<li>Tên file: <code>System_Data.bk_20220315220932.zip.zip.zip...</code> (50+ lần <code>.zip</code>)</li>
<li><strong>Tổng path vượt 260 ký tự → Windows không tìm thấy file</strong></li>
</ul>
<hr>
<h2>🔍 Hiểu Rõ MAX_PATH Limitation</h2>
<h3><strong>MAX_PATH là gì?</strong></h3>
<pre><code>MAX_PATH = 260 characters (tính cả drive + path + filename)
</code></pre>
<p><strong>Ví dụ:</strong></p>
<pre><code>D:\Data\Logs\mPOS_CoreProcessing\System\older180_old_20220315-20220913\
System_Data.bk_20220315220932.zip.zip.zip.zip.zip...
├── Drive: D:\                                           = 3 ký tự
├── Path: Data\Logs\mPOS_CoreProcessing\System\         = 45 ký tự
├── Folder: older180_old_20220315-20220913\             = 32 ký tự
├── Filename: System_Data.bk_20220315220932.zip.zip...  = 200+ ký tự
└── TOTAL: 280+ ký tự &gt; 260 ❌ LỖI!
</code></pre>
<h3><strong>Tại sao có limit này?</strong></h3>
<ul>
<li>Windows thừa kế từ <strong>DOS era</strong> (1980s)</li>
<li>DOS chỉ support 8.3 filename (<code>FILE.TXT</code>)</li>
<li>Modern NTFS thực ra support <strong>32,767 ký tự</strong></li>
<li>Nhưng Windows API còn giữ legacy limit 260</li>
</ul>
<h3><strong>Trường hợp bạn: Batch Script Vòng Lặp</strong></h3>
<p><strong>Lý do folder <code>older180_old_20220315-20220913</code> có file tên dài:</strong></p>
<pre><code>Batch script chạy lặp lại:
  Lần 1: file.zip
  Lần 2: file.zip.zip (script lại zip)
  Lần 3: file.zip.zip.zip (script lại zip)
  ...
  Lần 50+: file.zip.zip.zip...zip (tên = 200+ ký tự)
</code></pre>
<p><strong>Đó là vì:</strong></p>
<ul>
<li>❌ Batch script có bug → vòng lặp vô hạn</li>
<li>❌ Mỗi lần lặp lại zip file một lần</li>
<li>❌ Tên file càng lúc càng dài</li>
<li>❌ Cuối cùng vượt 260 ký tự → không xóa được</li>
</ul>
<p><strong>Giải pháp:</strong></p>
<ol>
<li>✅ Dùng UNC path <code>\\?\</code> để xóa folder</li>
<li>✅ Fix batch script → bỏ vòng lặp</li>
<li>✅ Thêm check: if file exists → don't zip again</li>
</ol>
<hr>
<h2>✅ Giải Pháp: UNC Path (<code>\\?\</code>)</h2>
<h3><strong>UNC Path là gì?</strong></h3>
<p><strong>UNC = Universal Naming Convention</strong></p>
<pre><code>Bình thường:  D:\folder\file.txt        (260 ký tự limit)
UNC path:     \\?\D:\folder\file.txt    (32,767 ký tự limit)
</code></pre>
<h3><strong>Cách hoạt động:</strong></h3>
<pre><code>\\?\ = Tell Windows: "Bypass MAX_PATH check, use long filename"
</code></pre>
<p><strong>So sánh:</strong></p>

Path Type | Limit | Dùng cho
-- | -- | --
Regular | 260 ký tự | File/folder thường
UNC (\?) | 32,767 ký tự | File/folder tên dài
Network (\server\share) | 32,767 ký tự | Network path


<hr>
<h2>💻 Code: Delete Folder Có Tên Dài</h2>
<h3><strong>Script PowerShell (Đơn giản):</strong></h3>
<pre><code class="language-powershell">$folder = "D:\Data\Logs\mPOS_CoreProcessing\System\older180_old_20220315-20220913"
$uncPath = "\\?\$folder"

try {
    Remove-Item -Path $uncPath -Recurse -Force -ErrorAction Stop
    Write-Host "✅ XÓA THÀNH CÔNG" -ForegroundColor Green
} catch {
    Write-Host "❌ Lỗi: $_" -ForegroundColor Red
}
</code></pre>
<hr>
<h2>📚 Tham khảo</h2>
<ul>
<li><strong>Microsoft Docs:</strong> <a href="https://docs.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation">MAX_PATH Limitation</a></li>
<li><strong>UNC Path:</strong> <a href="https://en.wikipedia.org/wiki/Path_(computing)#UNC">Universal Naming Convention</a></li>
<li><strong>PowerShell Docs:</strong> <a href="https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.management/remove-item">Remove-Item</a></li>
</ul>
<hr>
<p><strong>Viết bởi:</strong> System Admin<br>
<strong>Ngày:</strong> 29/01/2026<br>
<strong>Version:</strong> 1.0</p></body></html><!--EndFragment-->
</body>
</html># 📚 Wiki: MAX_PATH Limitation & UNC Path Solution

---

## 🔴 Vấn đề: File/Folder Có Tên Quá Dài

### **Triệu chứng:**
```
Error: Could not find a part of the path 'System_Data.bk_20220315220932.zip.zip.zip...'
```

### **Nguyên nhân:**
- **Windows giới hạn path ≤ 260 ký tự** (MAX_PATH)
- Tên file: `System_Data.bk_20220315220932.zip.zip.zip...` (50+ lần `.zip`)
- **Tổng path vượt 260 ký tự → Windows không tìm thấy file**

---

## 🔍 Hiểu Rõ MAX_PATH Limitation

### **MAX_PATH là gì?**
```
MAX_PATH = 260 characters (tính cả drive + path + filename)
```

**Ví dụ:**
```
D:\Data\Logs\mPOS_CoreProcessing\System\older180_old_20220315-20220913\
System_Data.bk_20220315220932.zip.zip.zip.zip.zip...
├── Drive: D:\                                           = 3 ký tự
├── Path: Data\Logs\mPOS_CoreProcessing\System\         = 45 ký tự
├── Folder: older180_old_20220315-20220913\             = 32 ký tự
├── Filename: System_Data.bk_20220315220932.zip.zip...  = 200+ ký tự
└── TOTAL: 280+ ký tự > 260 ❌ LỖI!
```

### **Tại sao có limit này?**
- Windows thừa kế từ **DOS era** (1980s)
- DOS chỉ support 8.3 filename (`FILE.TXT`)
- Modern NTFS thực ra support **32,767 ký tự**
- Nhưng Windows API còn giữ legacy limit 260

### **Trường hợp bạn: Batch Script Vòng Lặp**

**Lý do folder `older180_old_20220315-20220913` có file tên dài:**

```
Batch script chạy lặp lại:
  Lần 1: file.zip
  Lần 2: file.zip.zip (script lại zip)
  Lần 3: file.zip.zip.zip (script lại zip)
  ...
  Lần 50+: file.zip.zip.zip...zip (tên = 200+ ký tự)
```

**Đó là vì:**
- ❌ Batch script có bug → vòng lặp vô hạn
- ❌ Mỗi lần lặp lại zip file một lần
- ❌ Tên file càng lúc càng dài
- ❌ Cuối cùng vượt 260 ký tự → không xóa được

**Giải pháp:**
1. ✅ Dùng UNC path `\\?\` để xóa folder
2. ✅ Fix batch script → bỏ vòng lặp
3. ✅ Thêm check: if file exists → don't zip again

---

## ✅ Giải Pháp: UNC Path (`\\?\`)

### **UNC Path là gì?**

**UNC = Universal Naming Convention**

```
Bình thường:  D:\folder\file.txt        (260 ký tự limit)
UNC path:     \\?\D:\folder\file.txt    (32,767 ký tự limit)
```

### **Cách hoạt động:**

```
\\?\ = Tell Windows: "Bypass MAX_PATH check, use long filename"
```

**So sánh:**

| Path Type | Limit | Dùng cho |
|-----------|-------|----------|
| **Regular** | 260 ký tự | File/folder thường |
| **UNC (\\?\)** | 32,767 ký tự | File/folder tên dài |
| **Network (\\server\share)** | 32,767 ký tự | Network path |

---

## 💻 Code: Delete Folder Có Tên Dài

### **Script PowerShell (Đơn giản):**

```powershell
$folder = "D:\Data\Logs\mPOS_CoreProcessing\System\older180_old_20220315-20220913"
$uncPath = "\\?\$folder"

try {
    Remove-Item -Path $uncPath -Recurse -Force -ErrorAction Stop
    Write-Host "✅ XÓA THÀNH CÔNG" -ForegroundColor Green
} catch {
    Write-Host "❌ Lỗi: $_" -ForegroundColor Red
}
```

---

## 📚 Tham khảo

- **Microsoft Docs:** [[MAX_PATH Limitation](https://docs.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation)](https://docs.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation)
- **UNC Path:** [[Universal Naming Convention](https://en.wikipedia.org/wiki/Path_(computing)#UNC)](https://en.wikipedia.org/wiki/Path_(computing)#UNC)
- **PowerShell Docs:** [[Remove-Item](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.management/remove-item)](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.management/remove-item)

---

**Viết bởi:** System Admin  
**Ngày:** 29/01/2026  
**Version:** 1.0