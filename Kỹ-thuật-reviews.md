
### Nhóm 50:
1. Chu Quỳnh Trang
2. Bùi Thị Bích Thảo
3. Trịnh Hữu Huy
4. Bùi Thị Hoa
5. Nguyễn Khắc Bình 

***

# Kỹ thuật reviews
Định nghĩa: là kỹ thuật là work product được phân chia cho reviewer để kiểm tra và phản hồi.
Phân loại: có 4 kỹ thuật reviews là:

***

**1. Informal Review : không hình thức**
- Trao đổi ngoài lề
- Kiềm tra cho bạn
- Lập trình theo cặp

***

**2. Peer Review : thuộc semi formal review (bán hình thức)**
- Chủ trì bởi người điều phối (không phải tác giả): Đồng nghiệp (Peer) / Chuyên gia (Technical expert)
- Cuộc họp thảo luận nhằm đạt được sự đồng thuận về vấn đề kỹ thuật.
- Người tham gia : là người có kiến thức về vấn đề đó: Kiến trúc sư, trưởng thiết kế, thành viên chủ chốt

***

**3. Walkthrough : lần bước, thuộc semi formal review**
- Chủ trì bởi tác giả của tài liệu / mã nguồn.
- Tài liệu / mã nguồn được giải thích từng bước, nhằm : Đạt sự hiểu rõ, sự đồng thuận, thu thập thông tin/ phản hồi như thảo luận, đề xuất, góp ý
- Người tham gia : 
- Trong hoặc ngoài nhóm : đề xuất sửa chữa tốt hơn
- Trong hoặc ngoài ngành: nhiều ý kiến hơn, hỗ trợ lẫn nhau.

***

**4. Inspection :** 
- Là loại rà soát hình thức nhất (Formal Review)  Theo quy trình các bước
- Chủ trì bởi người điều phối đã được đào tạo
- Tài liệu/ mã nguồn được rà soát theo các luật (rules) và danh sách cần kiểm tra (checklist). Tất cả các sai sót được lập văn bản.
- Người tham gia : phân rõ vai trò của người tham gia trong quy trình.

***

### Kỹ thuật sử dụng: inspection
Danh sách các lỗi cần kiểm tra:

***

a. _Structure_
- Does the code completely and correctly implement the design?
- Does the code conform to any pertinent coding standards?
- Is the code well-structured, consistent in style, and consistently formatted?
- Are there any uncalled or unneeded procedures or any unreachable code?
- Are there any leftover stubs or test routines in the code?
- Can any code be replaced by calls to external reusable components or library functions?
- Are there any blocks of repeated code that could be condensed into a single procedure?
- Is storage use efficient?
- Are symbolic used rather than “magic number” constants or string constants?
- Are any modules excessively complex and should be restructured or split into multiple routines?

***

b. _Documentation_
- Is the code clearly and adequately documented with an easy-to-maintain commenting style?
- Are all comments consistent with the code?

***

c. _Variables_
- Are all variables properly defined with meaningful, consistent, and clear names?
- Do all assigned variables have proper type consistency or casting?
- Are there any redundant or unused variables?

***

d. _Arithmetic Operations_
- Does the code avoid comparing floating-point numbers for equality?
- Does the code systematically prevent rounding errors?
- Does the code avoid additions and subtractions on numbers with greatly different magnitudes?
- Are divisors tested for zero or noise?

***

e. _Loops and Branches_
- Are all loops, branches, and logic constructs complete, correct, and properly nested?
- Are the most common cases tested first in IF- -ELSEIF chains?
- Are all cases covered in an IF- -ELSEIF or CASE block, including ELSE or DEFAULT clauses?
- Does every case statement have a default?
- Are loop termination conditions obvious and invariably achievable?
- Are indexes or subscripts properly initialized, just prior to the loop?
- Can any statements that are enclosed within loops be placed outside the loops?
- Does the code in the loop avoid manipulating the index variable or using it upon exit from the loop?

***

f. _Defensive Programming_
- Are indexes, pointers, and subscripts tested against array, record, or file bounds?
- Are imported data and input arguments tested for validity and completeness?
- Are all output variables assigned?
- Are the correct data operated on in each statement?
- Is every memory allocation deallocated?
- Are timeouts or error traps used for external device accesses?
- Are files checked for existence before attempting to access them?
- Are all files and devices are left in the correct state upon program termination?

***

### Tiến trình inspection:
1. Planning: lập kế hoạch
2. Kick-off: khởi đầu
3. Preparation: chuẩn bị 
*3.1. Review meeting: Họp xét duyệt
*3.2. Rework: Làm lại
*3.3. Follow up: Tiếp tục