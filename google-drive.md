* `https://drive.google.com/open?id=0BwQKHaQz0RYMVlFEdlF6VWstSVk
replace `open?` to `uc?export=view&` để lưu vào src <img> display ảnh.
* get direct url: `https://drive.google.com/uc?id=0BwQKHaQz0RYMVlFEdlF6VWstSVk`
* View file pdf, docx, ... bằng google drive:
`<iframe src="https://docs.google.com/viewer?url=<%= file.file.url %>&embedded=true" width="100%" height="800" ><p>Your browser does not support iframes.</p></iframe>`
