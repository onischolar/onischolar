<div align="center">

<a href="https://onischolar.com/desktop"><img src="assets/icon.png" width="112" alt="OniScholar"></a>

# OniScholar

**Quản lý tài liệu tham khảo, làm mới cho tác nhân AI**

Thu thập, đọc, trích dẫn, viết và dàn trang trong một ứng dụng.<br>
Các tác nhân AI như Codex và Claude Code trực tiếp quản lý thư viện của bạn.

<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fdl.onischolar.com%2Fdesktop%2Flatest-mac.yml&query=%24.version&prefix=v&label=version&style=flat-square&color=2F4BF5" alt="Phiên bản mới nhất"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/macOS-13%2B-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS 13+"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 và 11"></a>
<a href="https://github.com/onischolar/onischolar/discussions"><img src="https://img.shields.io/badge/community-Discussions-39E3B4?style=flat-square" alt="Thảo luận cộng đồng"></a>

[**Tải về**](https://onischolar.com/desktop) · [Hướng dẫn chuyển đổi](https://onischolar.com/desktop/migrate) · [Trợ giúp](https://onischolar.com/desktop/help) · [Thảo luận](https://github.com/onischolar/onischolar/discussions)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · **Tiếng Việt** · [Bahasa Indonesia](README.id.md)

<br>

<img src="assets/library.png" alt="Thư viện OniScholar" width="100%">

</div>

<br>

## Điểm nổi bật

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/icons/agents.svg" width="40" alt=""><br>
**Dành cho tác nhân AI**<br>
Thư viện là một thư mục để tác nhân tìm kiếm, đọc, chỉnh sửa và dàn trang.

</td>
<td width="33%" valign="top">

<img src="assets/icons/migrate.svg" width="40" alt=""><br>
**Chuyển từ Zotero sang**<br>
Mục, ghi chú, đánh dấu và PDF đi cùng. Cả EndNote, Mendeley và NoteExpress.

</td>
<td width="33%" valign="top">

<img src="assets/icons/pdf.svg" width="40" alt=""><br>
**Thả PDF vào**<br>
Tiêu đề, tác giả và tạp chí tự điền, PDF truy cập mở được đính kèm.

</td>
</tr>
<tr>
<td valign="top">

<img src="assets/icons/write.svg" width="40" alt=""><br>
**Đọc đâu viết đó**<br>
Vừa viết vừa dàn trang, gõ <code>[@</code> để trích dẫn, không cần cài LaTeX.

</td>
<td valign="top">

<img src="assets/icons/rankings.svg" width="40" alt=""><br>
**Xếp hạng tạp chí trong tầm mắt**<br>
CAS, JCR, hệ số ảnh hưởng, CCF và CSSCI ở cột riêng, xem được ngoại tuyến.

</td>
<td valign="top">

<img src="assets/icons/cite.svg" width="40" alt=""><br>
**Trích dẫn trong Word và WPS**<br>
Hơn 10.000 kiểu, gồm GB/T 7714—2025 và 287 kiểu Trung Quốc.

</td>
</tr>
</table>

<br>

## Thiết kế cho tác nhân AI

OniScholar được thiết kế cho một thư viện mà con người và tác nhân cùng dùng. Codex, Claude Code, WorkBuddy, Doubao, DeepSeek Harness và các tác nhân khác có thể tìm tài liệu, đọc toàn văn, viết ghi chú, sắp xếp bộ sưu tập, chèn trích dẫn vào bản thảo và dàn trang thành PDF.

<img src="assets/architecture.png" alt="Cách OniScholar làm việc với tác nhân AI" width="100%">

- **Thư viện là một thư mục**: mỗi tài liệu là một tệp Markdown, siêu dữ liệu ở đầu, ghi chú và đánh dấu bên dưới. Tệp `AGENTS.md` ở thư mục gốc giải thích định dạng cho tác nhân. Khi tác nhân ghi một câu trích kèm số trang vào ghi chú, đoạn đó được đánh dấu trong PDF.
- **Dòng lệnh `oni`**: nhập, đọc toàn văn từng trang, tìm kiếm, tạo danh mục tài liệu tham khảo, kiểm tra và dàn trang bản thảo, kết quả trả về dạng JSON có cấu trúc. Chỉ kết nối với ứng dụng đang chạy trên cùng máy tính.
- **onischolar Skill**: quy định rõ quy trình làm việc và quy tắc dẫn chứng. Mỗi nhận định đều nêu nguồn, đến tận trang PDF khi có toàn văn, và mọi danh mục tài liệu tham khảo đều lấy từ thư viện.
- **Mọi thay đổi đều hoàn tác được**: mỗi lần sửa tài liệu hay bản thảo đều được lưu phiên bản, mục đã xóa nằm trong thùng rác.

Gửi dòng này cho tác nhân, nó sẽ tự cài Skill:

```text
Install the onischolar Skill from https://onischolar.com/skills/onischolar/install.md
```

Sau đó hãy yêu cầu, chẳng hạn:

> Tìm các bài báo về Transformer trong thư viện của tôi, đọc toàn văn và ghi phương pháp cốt lõi của từng bài vào ghi chú.

<br>

## Chuyển từ Zotero, EndNote, Mendeley hoặc NoteExpress

OniScholar có đủ mọi tính năng của Zotero bản miễn phí, và chuyển sang chỉ mất vài phút.

<img src="assets/migrate.png" alt="Chuyển từ bốn phần mềm quản lý tài liệu tham khảo sang OniScholar" width="100%">

- **Mang cả thư viện Zotero sang trong một bước**: chọn **Add → Migrate from Zotero**, các mục, bộ sưu tập, thẻ, ghi chú, đánh dấu và chú thích PDF cùng tệp PDF đính kèm sẽ đi theo. Zotero vẫn mở được và dữ liệu giữ nguyên. Lần chạy sau chỉ thêm các mục mới.
- **Tài liệu Word bạn đã soạn với Zotero**: chọn **Import Zotero** trên thẻ OniScholar, OniScholar sẽ tiếp quản các trích dẫn và danh mục tài liệu tham khảo.
- **EndNote, Mendeley và NoteExpress**: xuất ra RIS hoặc BibTeX rồi nhập vào, mục trùng được bỏ qua, sau đó nhập thư mục chứa PDF.

Hướng dẫn từng bước cho mỗi ứng dụng có trong [hướng dẫn chuyển đổi](https://onischolar.com/desktop/migrate).

<br>

## Thả PDF vào, có ngay tài liệu

- **Thông tin tự điền**: OniScholar đọc DOI, arXiv ID, ISBN hoặc PMID trong PDF rồi bổ sung tiêu đề, tác giả và tạp chí. PDF không có mã định danh được nhận dạng trên đám mây khi bạn đã đăng nhập. Tệp gốc giữ nguyên.
- **Nhập cả thư mục một lần**, thêm bằng DOI, arXiv ID, ISBN, PMID hoặc ADS bibcode, hoặc nhập BibTeX, RIS và Zotero RDF.
- **Đính kèm PDF truy cập mở**; tài liệu còn thiếu toàn văn chỉ cần một cú nhấp để tìm.
- **Lưu từ Chrome và Safari** chỉ với một cú nhấp khi đang đọc.
- **Bộ sưu tập, thẻ và gộp mục trùng**, trường nào cũng sửa được.

<br>

## Thư viện và bài viết trong một ứng dụng

Không còn phải chuyển qua lại giữa phần mềm quản lý tài liệu tham khảo, Word và Overleaf. Viết bằng Markdown và xem PDF đã dàn trang ngay bên cạnh khi đang gõ. Bản xem trước chính là tệp bạn xuất ra.

<img src="assets/writer.png" alt="Chế độ viết kèm bản xem trước PDF đã dàn trang" width="100%">

- **Gõ `[@` để trích dẫn**: **Related to this paragraph** gợi ý những đoạn bạn đã đánh dấu trong PDF, sẵn sàng chèn kèm số trang
- **Công thức, bảng, chú thích chân trang và hình**, cùng định lý, thuật toán và hình con: công thức theo cú pháp LaTeX, đánh số tự động và mục lục tự tạo
- **Bản xem trước theo kịp bạn**: làm mới ngay khi bạn ngừng gõ; nhấp vào trích dẫn hoặc hình để đến đúng chỗ, nhấp đúp vào đoạn văn để về dòng tương ứng trong trình soạn thảo
- **Đổi mẫu trong một cú nhấp**: có sẵn luận văn tiếng Trung, IEEE Transactions, bài NeurIPS phản biện ẩn danh, bài viết chung, APA 7 và MLA 9; mã nguồn các mẫu và hướng dẫn tự tạo mẫu nằm tại [onischolar/templates](https://github.com/onischolar/templates)
- **Kiểm tra trích dẫn và chẩn đoán dàn trang**: tài liệu còn thiếu và trích dẫn không xác định được liệt kê từng mục, nhấp một cái là đến đúng dòng
- **Bản thảo là tệp `.md` thuần**, mở được bằng mọi trình soạn thảo hoặc lưu trong Git

<br>

## Tài liệu tiếng Trung, dùng được ngay

- **Lưu từ CNKI**: tiện ích trình duyệt hoạt động với CNKI, lưu một bài báo hoặc nhiều kết quả tìm kiếm đã chọn, đầy đủ tiêu đề, tác giả, tóm tắt và từ khóa tiếng Trung
- **GB/T 7714—2025**: mỗi phiên bản 2025 và 2015 có sẵn ba kiểu, dùng được ngoại tuyến; bản thảo mới mặc định dùng kiểu đánh số 2025
- **287 kiểu cho tạp chí và luận văn Trung Quốc**, cùng một mẫu luận văn tiếng Trung

<br>

## Xếp hạng tạp chí và hệ số ảnh hưởng

Xem xếp hạng của từng tạp chí ngay trong danh sách tài liệu, khỏi phải tra từng bài.

<img src="assets/rankings.png" alt="Xếp hạng tạp chí trong danh sách tài liệu" width="100%">

Hỗ trợ phân khu CAS và tạp chí Top, tứ phân vị JCR, hệ số ảnh hưởng, CCF, PKU Core, CSSCI và CSCD. Xếp hạng có cột và bộ lọc riêng, dữ liệu lưu trên máy tính nên dùng được ngoại tuyến.

<br>

## Đọc và dịch

<img src="assets/reader.png" alt="Trình đọc với các đoạn đánh dấu và ghi chú" width="100%">

- **Đánh dấu và ghi chú luôn gắn với trang** và được tập hợp trong ghi chú của từng tài liệu
- **Hỏi bất kỳ PDF nào**; câu trả lời dẫn số trang
- **Dịch** vùng chọn, một câu hoặc một đoạn
- **Dùng API của riêng bạn**: các dịch vụ theo định dạng OpenAI, Claude và các gói lập trình

<br>

## Trích dẫn trong Word và WPS

Nếu máy đã cài Word hoặc WPS Writer, OniScholar tự thêm thẻ của mình khi khởi động. Không cần thiết lập gì.

- **Hơn 10.000 kiểu trích dẫn**, cùng mọi kiểu CSL, đổi bất cứ lúc nào
- **Cập nhật trong một cú nhấp**, làm mới mọi trích dẫn và danh mục tài liệu tham khảo
- **Cảnh báo rút bài**: tài liệu bị đánh dấu đã rút hoặc bị nêu quan ngại được liệt kê trước khi cập nhật
- **Keep Text**: chuyển trích dẫn thành văn bản thường để chia sẻ với người không dùng OniScholar

<br>

## Đồng bộ và sao lưu

- Tài liệu, bộ sưu tập, thẻ, ghi chú và chú thích được đồng bộ giữa các máy tính của bạn
- Sao lưu hằng ngày, giữ 7 bản theo ngày và 4 bản theo tuần gần nhất
- Bản cập nhật tự cài đặt trong nền

<br>

## Tải về

| Hệ điều hành | Yêu cầu | Tải về |
|---|---|---|
| <img src="https://img.shields.io/badge/macOS-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS" align="center"> | macOS 13 trở lên, chip Apple và Intel | [onischolar.com](https://onischolar.com/desktop) |
| <img src="https://img.shields.io/badge/Windows-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows" align="center"> | Windows 10 hoặc 11, 64-bit | [onischolar.com](https://onischolar.com/desktop) |

Tải phiên bản mới nhất tại [onischolar.com](https://onischolar.com/desktop); ứng dụng tự cập nhật trong nền.

<br>

## Cộng đồng

- [**Issues**](https://github.com/onischolar/onischolar/issues/new/choose): báo lỗi và đề xuất tính năng
- [**Discussions**](https://github.com/onischolar/onischolar/discussions): hỏi đáp, mẹo hay và khoe thành quả
- [**templates**](https://github.com/onischolar/templates): mẫu dàn trang cho luận văn, tạp chí và bài tập môn học
- [**skills**](https://github.com/onischolar/skills): Skill và quy trình làm việc cho tác nhân AI

Mẫu và Skill của cộng đồng được liệt kê trong [`community-templates.json`](community-templates.json) và [`community-skills.json`](community-skills.json); xem [hướng dẫn đóng góp](CONTRIBUTING.md) để gửi mẫu hoặc Skill của bạn. Về tài khoản, gói và hóa đơn, hãy gửi email đến [support@onischolar.com](mailto:support@onischolar.com).

<br>

<div align="center">
<sub>© BunnyLabs LLC · OniScholar and the OniScholar logo are trademarks of BunnyLabs LLC</sub>
</div>
