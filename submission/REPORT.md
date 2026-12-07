# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Trần Việt Thịnh· MSSV: 2A202603661 · Mã học viên (`--team`): 2A202603661

Máy đo: CPU i5-11300H, số lõi 4 nhân / 8 luồng, RAM 7.8 GB, hệ điều hành Windows, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): compose.yaml

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| API Gateway, xác thực và tiếp nhận request | 5 | Kiểm tra request, xác thực thông tin và định tuyến. |
| Truy xuất thông tin giao dịch và feature | 15 | Lấy dữ liệu giao dịch, thông tin khách hàng và các đặc trưng cần thiết. |
| Tính toán điểm rủi ro và chạy mô hình AI | 30 | Thực hiện inference, tính fraud score và đánh giá rủi ro. |
| Tra vector | ≤ 25 (p99) | Tra cứu các giao dịch hoặc hành vi tương tự để phát hiện bất thường. |
| Ra quyết định, ghi audit log và phản hồi | 15 | 	Tổng hợp kết quả, đưa ra quyết định và ghi nhận lịch sử. |
| Dự phòng network và xử lý phụ trợ | 10 | Dành cho serialization, network overhead và biến động tải. |
Vì sao SLO đặt trên p99 chứ không phải trung bình: Giá trị trung bình có thể che giấu những request có độ trễ rất cao.Trong hệ thống phát hiện gian lận tài chính, độ trễ cao có thể khiến giao dịch bị trì hoãn, ảnh hưởng đến trải nghiệm người dùng và khả năng phát hiện gian lận theo thời gian thực.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): p50 = 14.09 ms, p99 = 29.06 ms.. Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: Khi dữ liệu tăng đến mức exact search không còn đáp ứng SLO 25 ms ở p99, nên chuyển sang ANN (Approximate Nearest Neighbor), chẳng hạn HNSW.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png`: conc = 8–16. Kiểm `L=X*R` so với `conc`: L = X × R khớp với conc trong sai số làm tròn ở tất cả các dòng. Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính: 3 replicas, tính theo ceil(2000/(1404.6×0.7)) = 3

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Nguồn: `results/sweep.csv`. Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | mặc định | 105,4 | 371,1 | 871,2 | `ef_search=20` | 0,9032 | 1557,5 |
| pg-vchordrq | mặc định | 23,6 | 394,3 | 891,3 | `probes=10` | 0,9017 | 1406,4 |
| pg-halfvec | mặc định | 92,0 | 185,6 | 891,1 | `ef_search=20` | 0,9004 | 2400,0 |
| qd-int8 | mặc định | 21,3 | 620,0 | 535,8 | `ef=64` (*) | 0,9507 | 1597,5 |

(*) Trong `results/sweep.csv`, điểm rẻ nhất của `qd-int8` có recall ≥ 0,90 về số liệu là `ef=32` (recall = 0,9070, QPS = 1220,9), nhưng lượt chạy đó có `errors = 8`, tức một phần truy vấn bị lỗi, nên QPS và độ trễ của nó không đáng tin. Vì vậy tôi chọn `ef=64` (recall = 0,9507, QPS = 1597,5, `errors = 0`), là điểm rẻ nhất có recall ≥ 0,90 mà chạy sạch lỗi. Đây là lựa chọn có chủ đích, không phải đọc nhầm dòng.
Dung lượng của Postgres là kích thước index (`size_mb`), còn của Qdrant là `disk_mb` của cả collection, nên hai cột này không so sánh ngang hàng được. Cột RAM của ba engine Postgres gần như bằng nhau (871–891 MB), nên cột này gần như không phân biệt được chúng.

VectorChord so với HNSW (thời gian build và cái giá phải trả): build 23,6 s so với 105,4 s, nhanh hơn khoảng 4,5 lần (và 3,9 lần so với `halfvec` 92,0 s). Cơ chế: VectorChord phân cụm kiểu IVF, nén vector bằng RaBitQ, và các bước này song song hóa tốt. HNSW thì phải chèn từng nút và tìm hàng xóm trên đồ thị nhiều tầng, nên tốn công hơn nhiều. Cái giá là index lớn hơn khoảng 6% (394,3 so với 371,1 MB) và phải tinh chỉnh `probes`. Ở `probes=1` recall chỉ 0,50, và cần `probes=10` mới qua 0,90. Ở vùng recall ≥ 0,90, QPS không hơn HNSW: 1406 so với 1557 ở ngưỡng 0,90, và 421 so với 425 ở recall ≈ 0,995. Mức chênh này nằm trong nhiễu (xem B2). Vậy lợi thế chính của VectorChord là thời gian build, không phải tốc độ truy vấn.

`halfvec` giảm dung lượng index đúng một nửa (185,6 so với 371,1 MB, −50,0%) vì mỗi chiều của vector chỉ dùng 2 byte thay vì 4. QPS có thể tăng (2400 so với 1557 ở `ef_search=20`) vì index nhỏ hơn thì ít trang cần đọc hơn, ít cache miss hơn và tốn ít băng thông bộ nhớ cho mỗi lần tính khoảng cách. Chiều tăng này lặp lại ở 5/6 mức `ef_search` (riêng `ef_search=320` thì ngang nhau), nhưng độ lớn của nó chưa chắc chắn do nhiễu ở B2. Cái giá là recall thấp hơn khoảng 0,003 (do làm tròn fp16), nên chưa đáng kể.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `qd-int8`, `ef=64`, 8 client; nguồn `results/sweep.csv`): QPS 511,5 / 826,8 / 1597,5 (trung bình 978,6, độ lệch chuẩn ≈ 559, tức ≈ 57%), recall 0,9507 / 0,9507 / 0,9507. Khác biệt tối thiểu đáng tin giữa hai cấu hình: với QPS, chỉ tin chênh lệch lớn hơn khoảng 1100 QPS (bằng khoảng dao động của 3 lần chạy, gấp ≈ 3,1 lần giữa lần cao nhất và thấp nhất). Với mức này thì hầu hết khác biệt QPS ở B1 (1221–2400) đều chưa tách khỏi nhiễu. Với recall, chạy lại cùng index cho kết quả y hệt đến 4 chữ số, nhưng ở B3, rebuild index với cùng tham số làm recall lệch tới 0,009 (m=16) và 0,05 (m=4), nên chỉ nên coi chênh lệch từ ≈ 0,01 trở lên là thật.
Hai lần chạy đầu có `errors=8` và server dùng ít core hơn (1,29 và 1,77 so với 2,35), nên dao động này lẫn cả lỗi lẫn tranh chấp CPU. Đây là cận trên, cần chạy lại thêm để ước lượng chắc hơn. Một bằng chứng nhiễu nữa: `pg-hnsw ef_search=40` ở 8 client cho 1404,6 QPS và p99 14,79 ms trong `results/ramp.csv` / `ramp.png` (16:07), nhưng chỉ 858,1 QPS và p99 29,01 ms trong sweep (16:33), chênh khoảng 1,6 lần.

**B3.** Bảng PaySim (`results/fraud.csv`; HNSW lấy lần build sau, 16:51–16:52; k = 10):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| exact (không index) | — | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 29,06 |
| hnsw | m=16, ef_c=64, `ef_search=5` | 0,4792 | 0,5004 | 0,8741 | 0,9654 | 1,647 |
| hnsw | m=16, ef_c=64, `ef_search=10` | 0,9457 | 1,0000 | 0,8780 | 0,9762 | 1,284 |
| hnsw | m=16, ef_c=64, `ef_search=40` | 0,9613 | 1,0000 | 0,8851 | 0,9780 | 3,149 |
| hnsw | m=16, ef_c=64, `ef_search=100` | 0,9670 | 1,0000 | 0,8900 | 0,9789 | 3,301 |
| hnsw | m=4, ef_c=16, `ef_search=5` | 0,4491 | 0,5004 | 0,8701 | 0,9598 | 1,597 |
| hnsw | m=4, ef_c=16, `ef_search=40` | 0,8586 | 1,0000 | 0,8849 | 0,9766 | 1,741 |
| ivfflat | lists=265, `probes=1` | 0,8803 | 0,9983 | 0,8953 | 0,9780 | 2,329 |
| ivfflat | lists=265, `probes=2` | 0,9796 | 0,9998 | 0,8915 | 0,9797 | 2,237 |
| ivfflat | lists=265, `probes=32` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 9,070 |

- **B3a.** Các cấu hình có `fill` < 1 là `hnsw ef_search=5` (fill ≈ 0,50 với cả m=16 và m=4) và `ivfflat probes=1` (0,9983; `probes=2` vẫn còn 0,9998). Với HNSW, `ef_search=5` nhỏ hơn k=10 nên danh sách ứng viên chỉ chứa tối đa 5 hàng, và truy vấn trả về khoảng một nửa số hàng yêu cầu. Với IVFFlat, `probes=1` chỉ quét 1 trong 265 list, và có list chứa ít hơn 10 vector. Không có exception hay lỗi nào: Postgres trả về ít hàng hơn một cách im lặng, và truy vấn vẫn "thành công". Metric production phát hiện được là fill rate (số hàng trả về / k) theo từng truy vấn, kèm cảnh báo khi số hàng < k hoặc tỉ lệ kết quả rỗng tăng. Ở `ef_search=5`, recall 0,4792 chia cho fill 0,5004 còn khoảng 0,96. Nghĩa là phần lớn recall mất đi là do thiếu hàng, không phải do sai láng giềng.
- **B3b.** Chuẩn so sánh là exact: recall 1,00, catch@1% 0,8915.
  - (i) `ef_search` nhỏ nhất (=5, m=16): recall giảm 52,1 điểm (1,00 → 0,479), catch@1% chỉ giảm 1,7 điểm (0,8915 → 0,8741). Ở lần build trước, mức giảm là 53,0 và 4,6 điểm (0,4696 và 0,8456).
  - (ii) m=4 (điểm tốt nhất, `ef_search=40`): recall giảm 14,1 điểm (→ 0,8586), catch@1% chỉ giảm 0,7 điểm (→ 0,8849). Lần build trước là 17,3 và 2,3 điểm (0,8273 và 0,8688).
  - Cơ chế: điểm gian lận được tính từ nhãn của các láng giềng gần nhất, tức là tỉ lệ gian lận trong vùng lân cận. Láng giềng xấp xỉ vẫn nằm trong cùng vùng không gian và có tỉ lệ nhãn tương tự, nên điểm số và thứ hạng gần như không đổi. Recall thì đòi hỏi đúng danh tính của từng láng giềng, nên khắt khe hơn nhiều. Phần còn lại của sụt giảm ở `ef_search=5` là do fill (B3a).
  - **Kết luận cho hội đồng:** nên đặt SLO trên cả hai, với vai trò khác nhau. Recall (kèm fill) là chỉ báo sức khỏe của index: đo được trực tuyến ngay, không cần nhãn, nên dùng làm guardrail nhanh để bắt lỗi cấu hình như `ef_search` quá nhỏ hay index hỏng. Nhưng recall là proxy lệch: ở m=4 nó rơi xuống 0,8586 (sẽ vi phạm ngưỡng 0,90) trong khi catch@1% chỉ mất 0,7 điểm, và ngược lại exact có recall 1,00 vẫn không biết dữ liệu đã trôi (B3d). Catch@1% mới là mục tiêu nghiệp vụ, nhưng cần nhãn thật đến trễ, nên chỉ đánh giá được theo chu kỳ. Vì vậy: ngưỡng recall đặt vừa phải để cảnh báo sớm, còn catch@1% là SLO cuối cùng quyết định có chấp nhận cấu hình hay không.
- **B3c.** Exact có catch@1% 0,8915, AUC 0,9796 nhưng p99 29,06 ms (p50 14,09 ms). HNSW m=16 `ef_search=100` đạt catch 0,890 (lần build trước 0,886) và AUC 0,9789, với p99 chỉ 2,4–3,3 ms, nhanh hơn khoảng 9–12 lần. IVFFlat `probes=2` trùng exact đến 4 chữ số (catch 0,8915, AUC 0,9797) với p99 2,24 ms (khoảng 13 lần) và build 0,55 s. ANN thậm chí có lúc nhỉnh hơn exact (`probes=1`: catch 0,8953), vì khác biệt này nằm trong nhiễu. Nhiễu giữa hai lần build HNSW cùng tham số là khoảng 0,02–0,03 catch (ví dụ 0,8456 so với 0,8741 ở `ef_search=5`), lớn hơn hầu hết chênh lệch giữa các mức `ef_search`.
  Ở quy mô 100 triệu giao dịch: exact là quét tuần tự, nên độ trễ tăng tuyến tính theo số hàng. Bộ PaySim hiện có 70 119 dòng (`step <= 327`), nên 100 000 000 / 70 119 ≈ 1 426 lần. Ngoại suy tuyến tính, p50 14,09 ms thành khoảng 20 s và p99 29,06 ms thành khoảng 41 s mỗi truy vấn (chưa tính song song hóa và hiệu ứng cache), không dùng được cho chấm điểm trực tuyến. ANN với `ef_search ≥ k` hoặc IVFFlat `probes ≥ 2` giữ được chất lượng phát hiện trong khoảng nhiễu. Điều kiện đi kèm là giám sát fill ≥ 1 và định kỳ so với exact trên một mẫu nhỏ để bắt trôi chất lượng.
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: `fraud_rate_by_week` (từ `bank-prepare`) tăng từ 0,00225 ở tuần 0 lên 0,02815 ở tuần 4, tức tăng 12,5 lần (+2,59 điểm phần trăm), trung bình khoảng ×1,88 mỗi tuần. Tỉ lệ gian lận không đứng yên, nên dữ liệu ở tuần 4 có phân phối nhãn khác hẳn dữ liệu đã dùng để dựng index.
  - Điểm gian lận được tính từ nhãn của các láng giềng gần nhất, nên index dựng từ dữ liệu cũ (tỉ lệ gian lận ≈ 0,2%) sẽ trả về láng giềng "cũ", không chứa các mẫu gian lận mới. Giao dịch gian lận mới có thể rơi vào vùng toàn nhãn sạch và bị chấm điểm thấp. Điều này ảnh hưởng tới catch@1% và AUC, nhưng recall so với exact thì không phát hiện được, vì exact trên cùng dữ liệu cũ cũng sai như vậy. Chênh lệch catch@1% giữa các cấu hình ANN ở B3 chỉ cỡ 0,01–0,03, nên mức trôi 12,5 lần nhiều khả năng tác động lớn hơn hẳn việc chọn `ef_search` hay m.
  - Luật độ tươi của bài (Phần D, `docs/LAB.md` mục 8) là `insert_lag_p99_s ≤ 2 s`: ca gian lận mới được xác nhận phải tra được trong vòng tối đa 2 giây. Vì làn sóng gian lận tăng nhanh theo tuần, ràng buộc này buộc phải nạp incremental: mỗi ca mới được chèn thẳng vào index đang chạy, không chờ rebuild theo lô. HNSW chèn thêm được ngay. IVFFlat cũng chèn được bằng cách xếp vào list có centroid gần nhất, nhưng centroid được huấn luyện trên dữ liệu cũ, nên khi phân phối trôi thì chất lượng giảm dần.
  - Do đó ngoài nạp incremental còn cần retrain centroid hoặc rebuild định kỳ để index theo kịp phân phối mới. Việc rebuild phải chạy nền (ví dụ `REINDEX CONCURRENTLY`) và không được làm `insert_lag_p99_s` vượt 2 s trong lúc chạy. Thời gian build ở B1 và B3 (IVFFlat 0,55 s, HNSW 10–13 s trên 70 119 dòng; VectorChord nhanh hơn HNSW khoảng 4,5 lần) cho biết chu kỳ rebuild khả thi. Ở Phần B tôi chưa đo `insert_lag_p99_s`, nên con số đó lấy từ Phần D.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`: k = 10, ef = 40; bảng 180 000 dòng, chi nhánh 1 có 17 605 dòng, chi nhánh 18 có 1 864 dòng, chi nhánh 95 có 358 dòng):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | post-filter | 0,392 | 0,379 | 5,379 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-strict | 1,000 | 0,9257 | 6,627 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-relaxed | 1,000 | 0,9347 | 2,604 | 0 | HNSW index scan |
| 1 (9,78%) | exact-btree | 1,000 | 1,0000 | 34,033 | 0 | btree bitmap + sort |
| 1 (9,78%) | rls | 0,392 | 0,379 | 7,009 | 0 | HNSW index scan |
| 1 (9,78%) | rls-iterative | 1,000 | 0,9257 | 19,173 | 0 | HNSW index scan |
| 1 (9,78%) | qdrant | 1,000 | 1,0000 | 37,744 | 0 | filtered HNSW (17 605 điểm khớp) |
| 18 (1,04%) | post-filter | 0,045 | 0,0437 | 3,232 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-strict | 1,000 | 0,9040 | 23,232 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-relaxed | 1,000 | 0,9520 | 10,272 | 0 | HNSW index scan |
| 18 (1,04%) | exact-btree | 1,000 | 1,0000 | 9,219 | 0 | btree bitmap + sort |
| 18 (1,04%) | rls | 0,045 | 0,0437 | 12,791 | 0 | HNSW index scan |
| 18 (1,04%) | rls-iterative | 1,000 | 0,9040 | 21,844 | 0 | HNSW index scan |
| 18 (1,04%) | qdrant | 1,000 | 1,0000 | 7,463 | 0 | payload-index scan (exact), 1 864 điểm khớp |
| 95 (0,2%) | post-filter | 1,000 | 1,0000 | 2,437 | 0 | btree bitmap + sort |
| 95 (0,2%) | iterative-strict | 1,000 | 1,0000 | 2,460 | 0 | btree bitmap + sort |
| 95 (0,2%) | iterative-relaxed | 1,000 | 1,0000 | 2,809 | 0 | btree bitmap + sort |
| 95 (0,2%) | exact-btree | 1,000 | 1,0000 | 3,018 | 0 | btree bitmap + sort |
| 95 (0,2%) | rls | 1,000 | 1,0000 | 5,284 | 0 | btree bitmap + sort |
| 95 (0,2%) | rls-iterative | 1,000 | 1,0000 | 6,637 | 0 | btree bitmap + sort |
| 95 (0,2%) | qdrant | 1,000 | 1,0000 | 3,323 | 0 | payload-index scan (exact), 358 điểm khớp |

- **C1.** Fill kỳ vọng tính tay là `ef_search × tỉ lệ chi nhánh / k` (index chỉ quét 40 ứng viên rồi mới lọc, nên chỉ giữ lại khoảng 40 × tỉ lệ hàng):
  - Chi nhánh 1: 40 × 0,0978 / 10 = 0,391, đo được 0,392.
  - Chi nhánh 18: 40 × 0,0104 / 10 = 0,042, đo được 0,045 (tức trung bình chỉ trả về 0,45 trong 10 hàng yêu cầu).
  - Chi nhánh 95: 40 × 0,002 / 10 = 0,008 nếu dùng HNSW, nhưng planner chuyển sang `btree bitmap + sort` nên fill đo được là 1,0. Công thức chỉ đúng khi planner chọn đường HNSW.
  - Recall xấp xỉ fill × 0,97 (0,379/0,392 và 0,0437/0,045), nghĩa là các hàng trả về vẫn đúng láng giềng, phần mất là do bị cắt bớt.
  - Trên màn hình, giao dịch viên của chi nhánh 1% (chi nhánh 18) sẽ thấy phần lớn truy vấn trả rỗng (0 dòng) hoặc chỉ 1 dòng thay vì 10 hàng xóm. Nếu coi số hàng trả về xấp xỉ Poisson với trung bình 0,45 (giả định, tôi không đo trực tiếp phân phối này) thì khoảng 64% truy vấn rỗng và 29% có đúng 1 dòng.
  - Kiểm thử "0 dòng lạ" chưa đủ vì nó đạt dễ dàng khi trả về ít hay không trả về gì. Cả bảng có `foreign_rows = 0` (kể cả `post-filter` và `rls` ở chi nhánh 18 với fill 0,045, và probe "quên đặt branch" ở C4 trả 0 dòng mà vẫn pass), nên một dịch vụ gần như trả rỗng vẫn qua kiểm thử an toàn. Cần thêm kiểm thử dương: số dòng thấy phải bằng đúng số dòng của chi nhánh, và fill, recall phải đạt ngưỡng.
- **C2.** Ở chi nhánh nhỏ nhất (95, 358 dòng), planner chọn `btree bitmap + sort` cho cả 6 chế độ có SQL, nên fill và recall đều 1,0 mà không cần iterative scan. Ở chi nhánh 18 (1,04%) planner vẫn giữ HNSW (fill 0,045), dù exact-btree ở đó vừa đúng vừa nhanh hơn.
  - Chi phí exact-btree ở chi nhánh 10% (17 605 dòng): p50 14,007 ms và p99 34,033 ms, chậm hơn HNSW iterative khoảng 9–11 lần ở p50 (1,226–1,508 ms) và 5–13 lần ở p99 (2,604–6,627 ms). Nguyên nhân là phải tính khoảng cách rồi sắp xếp toàn bộ các hàng của chi nhánh, nên chi phí tăng tuyến tính theo kích thước chi nhánh.
  - Ở 1%, exact nhanh hơn: p50 2,866 so với 4,052 (relaxed) và 4,415 (strict). Ở 0,2% hai bên ngang nhau (1,143 so với ≈ 1,2–1,3).
  - Luật chọn đường: số hàng của chi nhánh nhỏ (cỡ ≤ vài nghìn hàng, ví dụ ≈ 2 500, tương tự `full_scan_threshold` của Qdrant) thì dùng exact-btree. Chi nhánh lớn hơn thì dùng HNSW + iterative scan. Điểm giao nằm giữa 1 864 và 17 605 hàng, và dữ liệu hiện chưa có chi nhánh nào ở giữa, nên nên đo thêm một chi nhánh khoảng 3–5% để chốt ngưỡng. Quyết định nên đặt ở tầng ứng dụng theo số hàng chi nhánh, không giao cho planner.
- **C3.** Cả hai chế độ iterative (`SET hnsw.iterative_scan = strict_order` hoặc `relaxed_order`, pgvector ≥ 0.8.0) đều đưa fill về 1,0, vì index được quét tiếp cho đến khi đủ k dòng qua bộ lọc. Chúng khác nhau ở thứ tự trả về, recall và đuôi độ trễ:
  - Chi nhánh 1: strict recall 0,9257, p99 6,627 ms; relaxed recall 0,9347, p99 2,604 ms.
  - Chi nhánh 18: strict recall 0,904, p99 23,232 ms; relaxed recall 0,952, p99 10,272 ms.
  - Relaxed cho recall cao hơn và đuôi thấp hơn, nhưng danh sách trả về có thể lệch thứ tự khoảng cách nhẹ. Strict thì giữ đúng thứ tự, đổi lại tốn thêm CPU và độ trễ (và bị giới hạn bởi `hnsw.max_scan_tuples`).
  - Vì vậy khi dùng relaxed phải sắp xếp lại bên ngoài: đặt truy vấn lọc trong một CTE `MATERIALIZED` (có `LIMIT k`), rồi `ORDER BY distance` ở truy vấn ngoài. Nếu không, thứ hạng top-k có thể sai thứ tự.
  - Chênh lệch recall ở chi nhánh 1 (0,009) nằm trong nhiễu (xem B2), còn ở chi nhánh 18 (0,048) thì lớn hơn nhiễu.
  - `rls-iterative` có recall y hệt strict (0,9257 và 0,904), và RLS làm p50 tăng khoảng 2,5 lần (3,742 so với 1,508 ms ở chi nhánh 1) vì phải đánh giá policy cho từng hàng. Điều này khớp với GUIDE: RLS chỉ là bộ lọc sau index, nên không tự sửa recall.

- **C4.** Kết quả `leak` (`results/leak-20261207-172537.json`; tất cả 8 phép thử đều `pass = true`, tức kết quả đúng với kỳ vọng):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL branch` | 1 864 | 0 | đường an toàn |
| analyst, quên đặt branch | 0 | 0 | fail-closed: không có ngữ cảnh thì không thấy dòng nào |
| pool: request trước `SET` (session), request sau quên | 17 605 | 17 605 | rò chéo chi nhánh: ngữ cảnh của request trước còn trên connection |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | view chạy bằng quyền owner nên bỏ qua RLS |
| view `security_invoker=true` | 1 864 | 0 | đã sửa: view chạy bằng quyền người gọi |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | hàm chạy bằng quyền owner, nên top-k toàn ngân hàng |
| hàm `SECURITY INVOKER` (top-k) | 2 | 0 | đã sửa, nhưng chỉ còn 2/10 dòng (fill 0,2, cùng bệnh như C1) |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | đúng thiết kế cho ETL, nhưng phải nằm trong danh sách audit |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở `docs/GUIDE.md` mục 2.4 (policy dùng `nullif(current_setting('app.branch_id', true), '')::int`, bảng đã `ENABLE` và `FORCE ROW LEVEL SECURITY`):
  1. **Connection pool:** chỉ đặt `app.branch_id` bằng `SET LOCAL` trong transaction (không dùng `SET` mức session), và để pooler reset connection khi trả về (ví dụ `DISCARD ALL`). Nếu quên đặt thì policy cho 0 dòng (fail-closed, đã thấy ở probe "quên đặt branch"). CI: dùng pool kích thước 1, request A đặt branch, request B không đặt, và khẳng định B thấy 0 dòng với `foreign_rows = 0`.
  2. **View thường:** tạo mọi view trên bảng có RLS với `security_invoker = true` (PostgreSQL 15 trở lên), và không để owner là superuser hay `BYPASSRLS`. CI: quét `pg_class.reloptions` để mọi view trên bảng RLS đều có `security_invoker=true`, kèm probe bằng role `analyst` khẳng định `foreign_rows = 0`.
  3. **Hàm `SECURITY DEFINER`:** mặc định dùng `SECURITY INVOKER` (kết quả của probe sửa: 2 dòng, 0 dòng lạ). Nếu bắt buộc dùng DEFINER thì owner không có `BYPASSRLS`, đặt `search_path` cố định và lọc `branch_id` tường minh trong thân hàm. CI: truy vấn `pg_proc` (`prosecdef = true`) cho các hàm đụng bảng RLS và fail nếu không nằm trong danh sách cho phép, kèm probe top-k khẳng định `foreign_rows = 0`. Lưu ý hàm INVOKER chỉ trả 2/10 dòng (fill 0,2), nên cần bật iterative scan để lấy lại đủ k.
  4. **Role `BYPASSRLS`:** chỉ cấp cho role ETL (`etl_job`), ứng dụng không bao giờ kết nối bằng role này và chạy bằng role thường (`analyst`, NOBYPASSRLS). `FORCE ROW LEVEL SECURITY` đã áp RLS cho cả owner, nhưng superuser và `BYPASSRLS` vẫn luôn bỏ qua RLS. Vì vậy các role này phải nằm trong danh sách audit và có log kết nối. CI: `SELECT rolname FROM pg_roles WHERE rolbypassrls OR rolsuper` phải đúng bằng danh sách cho phép.
- **C5.** Qdrant không có RLS, nên phải bắt buộc filter `branch_id` ở một cổng duy nhất. Ứng dụng không cho client gọi thẳng Qdrant mà đi qua một lớp dịch vụ (API gateway hoặc proxy) giữ khóa API và tự chèn `must: [{key: "branch_id", match: {value: X}}]`. Giá trị `X` lấy từ danh tính đã xác thực (ví dụ claim trong JWT), tuyệt đối không lấy từ tham số do client gửi. Qdrant 1.20.3 (lab đang chạy) hỗ trợ JWT với claim `payload`, nên máy chủ có thể tự ép filter theo token. Payload index trên `branch_id` phải tạo **trước khi nạp dữ liệu**, để Qdrant lọc ngay trong lúc duyệt đồ thị HNSW (filterable HNSW). Khi số điểm khớp filter dưới `full_scan_threshold` (≈ 2 560 vector) thì Qdrant quét payload index, tức là exact. Ở bảng trên, chi nhánh 18 (1 864 điểm) và 95 (358 điểm) đều rơi vào đường exact này.
  - **Cái giá phải trả:**
    - **Qua gateway hoặc proxy:** thêm một hop độ trễ cho mỗi truy vấn (số đo trong lab gọi Qdrant trực tiếp nên chưa gồm hop này), và thêm một thành phần phải vận hành, bảo mật. Độ đúng vẫn phụ thuộc kỷ luật code ở tầng ứng dụng: không có lớp phòng vệ thứ hai trong DB như RLS và không có fail-closed mặc định (một đường code quên filter, hoặc khóa API lọt ra ngoài, là thấy toàn bộ dữ liệu). JWT `payload` giảm rủi ro này vì máy chủ tự ép filter, nhưng đổi lại niềm tin dồn vào nơi cấp token và khóa ký. Cần kiểm thử CI tương đương C4: truy vấn qua cổng bằng danh tính chi nhánh A phải có `foreign_rows = 0`, và khóa API trực tiếp vào Qdrant không được nằm ở phía client.
    - **Tách collection hoặc shard riêng cho mỗi chi nhánh** (cô lập cứng hơn): tốn RAM vì mỗi collection hay shard có đồ thị HNSW, segment và payload index riêng, và phức tạp vận hành khi có nhiều chi nhánh (tạo, giám sát, sao lưu, di chuyển và cập nhật từng collection).
    - **Payload index trên `branch_id`:** tốn thêm bộ nhớ và chi phí ghi.
    - **Hiệu năng đã đo:** chất lượng không đổi (fill 1,0, recall 1,0 ở cả ba chi nhánh), nhưng đuôi độ trễ ở chi nhánh lớn là cao nhất: p99 37,744 ms ở chi nhánh 1, cao hơn exact-btree (34,033 ms) và gấp khoảng 7 lần post-filter (5,379 ms), với p50 4,138 ms. Ở chi nhánh nhỏ thì nhanh (p99 7,463 và 3,323 ms).

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: đây là lượt duy nhất (`race-attempts.csv` có 1 dòng, 19:11:28). Dòng 2026-12-07 19:12:51, team 2A202603661, `pg-vchordrq`, `probes=12`: QPS 442,4; p99 169,2 ms; recall 0,9156; ghosts 0; write_ratio 0,996; mem 634,4 MB; size 394,3 MB; `slo_met=False`, `failed=p99`, `score=0,0`. File tương ứng: `results/race-2A202603661-pg-vchordrq-20261207-191251.json`. Trong 6 kiểm tra của cuộc đua, chỉ `p99` trượt; recall, no_errors, no_ghosts, fresh và writes_kept_up đều đạt.

`insert_lag_p99_s`: 1,231 (≤ 2 s, đạt; max 1,671) · `erasure_lag_p99_s`: 1,365 (max 1,732) · `write_ratio`: 0,996 (≥ 0,95, đạt; 2 995/3 000 insert và 239/240 xoá)

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. Tôi chọn `pg-vchordrq` `probes=12` vì ở B1 `probes=10` chỉ vừa qua recall 0,90 (0,9017) còn `probes=20` lên 0,9585, nên 12 giữ chút đệm. Kết quả: recall sau churn 0,9156 (đạt), và VectorChord build chỉ 23,6 s so với 105,4 s của HNSW.
2. `p99` trượt (169,2 so với 25 ms, gấp ≈ 6,8 lần) vì 16 client đã vượt đầu gối: `ramp.csv` cho thấy ở 8 client `pg-hnsw` đạt 1404,6 QPS với p99 14,79 ms, còn ở 16 client p99 đã lên 40,64 ms dù chỉ đọc. Trong cuộc đua server dùng 3,78 core (gần bão hòa như ramp: 3,68–3,86), mean 36,17 ms, QPS 442,4 và định luật Little cho L = 442,4 × 0,03617 = 16,0, tức hàng đợi đã chiếm gần hết độ trễ.
3. Một phần p99 là khởi động nguội: 3 khoảng 5 giây đầu có p99 4 671,8 / 984,3 / 255,7 ms (chỉ 47 truy vấn trong 5 giây đầu), `mem_mb` ban đầu 276,9 so với 980,7 ở lần churn. Nên p99 gộp 169,2 ms cao hơn lần churn cùng cấu hình (62,79 ms). Nhưng từ giây 15 trở đi p99 vẫn 73–119 ms (trung vị 88,6 ms), gấp 3–5 lần SLO, nên trượt là thật chứ không chỉ do làm nóng.
4. Độ tươi và xoá đạt nhờ IVF chèn rẻ (gán vào cụm gần nhất): insert lag p99 1,231 s, erasure lag p99 1,365 s, ghost 0. Các lần churn khác cho thấy khác biệt: `pg-halfvec` (HNSW) có insert lag p99 28,789 s và chỉ chèn được 2 624/3 000 (0,875 < 0,95); `qd-int8 ef=40` 2,662 s, `qd-binary` 2,658 s (kèm recall 0,6679 < 0,90), `qd-turbo` 3,49 s đều > 2 s; chỉ `qd-int8 ef=48` đạt (1,704 s).
5. Trong các lần chạy hiện có không cấu hình nào đạt cả sáu điều kiện SLO; gần nhất về p99 là `qd-int8 ef=48` (churn: p99 30,8 ms, recall 0,9363, insert lag 1,704 s) nhưng vẫn > 25 ms và có 16 `errors`. Hướng sửa cho Postgres: giảm `probes` về 10–11 (recall sweep 0,9017 nhưng đệm chỉ ≈ 0,002; B3b cho thấy catch@1% chỉ giảm ≈ 1,4 điểm ở recall 0,9457), hạ số client mỗi node về dưới đầu gối 8, và làm nóng cache trước khi đo nếu luật cuộc đua cho phép; chi nhánh nhỏ (C2) dùng exact-btree (p99 9,2 ms ở chi nhánh 1%).

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): **pgvector trong Postgres sẵn có (VectorChord, `pg-vchordrq`), có điều kiện đạt p99 trước khi lên production.** Lý do: một hệ thống, RLS fail-closed, độ tươi và xoá đạt (D). Nhưng p99 trong cuộc đua chưa đạt, nên đây là quyết định có điều kiện; Qdrant (`qd-int8`) là phương án dự phòng nếu không sửa được p99.

1. **Số đo.**
   - p99 / QPS / recall: đọc thuần 8 client, `probes=10`: p99 15,99 ms (≤ 25 ms), QPS 1406,4, recall 0,9017. Dưới tải cuộc đua (16 client + 50 insert/s + 4 xoá/s), `probes=12`: p99 169,2 ms (**không đạt**; ổn định 73–119 ms), QPS 442,4, recall 0,9156.
   - catch@1%: chưa đo trực tiếp cho `pg-vchordrq`. Số gần nhất ở B3: IVFFlat `probes=2` (recall 0,9796) catch 0,8915, bằng exact; HNSW `ef_search=10` (recall 0,9457) catch 0,878 (−1,35 điểm). Nhiễu giữa hai lần build cỡ 0,02–0,03.
   - fill chi nhánh 1% (chi nhánh 18): RLS/post-filter chỉ 0,045 (phần lớn truy vấn trả rỗng); iterative 1,0 (recall 0,904–0,952, p99 10,3–23,2 ms); exact-btree 1,0, recall 1,0, p99 9,2 ms.
2. **Cô lập chi nhánh.** RLS với `FORCE ROW LEVEL SECURITY`, ứng dụng chạy bằng role `analyst` (NOBYPASSRLS), đặt `app.branch_id` bằng `SET LOCAL`, quên đặt thì 0 dòng. Kiểm thử `leak` tái hiện cả 4 đường lách (pool rò 17 605 dòng; view superuser 178 136 dòng lạ; hàm `SECURITY DEFINER` 8/10 dòng lạ; role `BYPASSRLS` 178 136) và bản sửa cho 0 dòng lạ (`security_invoker=true`, `SECURITY INVOKER`). Rủi ro còn lại: role ETL (`BYPASSRLS`) và superuser vẫn bỏ qua RLS; RLS không sửa recall (fill 0,045), nên phải dùng iterative scan hoặc exact-btree; kiểm thử chỉ phủ 4 đường này (chưa phủ log, backup, replica).
3. **Dữ liệu nhạy cảm và quyền xoá.** Lịch sử giao dịch ngân hàng thuộc dữ liệu cá nhân nhạy cảm (NĐ 356/2025/NĐ-CP, Điều 4 khoản 1 điểm k và khoản 2); vector mã hoá từ giao dịch vẫn là dữ liệu cá nhân (Luật 91/2025/QH15, Điều 12 khoản 1), nên vector, bảng và index phải xử lý như dữ liệu gốc. Quyền yêu cầu xoá: Luật 91/2025/QH15, Điều 4 khoản 1 điểm d, thời hạn theo khoản 5. Thời hạn cụ thể theo NĐ 356/2025/NĐ-CP, Điều 5 khoản 4: phản hồi trong 2 ngày làm việc và thực hiện xoá trong 20 ngày (30 ngày nếu qua bên xử lý hoặc bên thứ ba; gia hạn tối đa 1 lần, không quá 20 ngày). Xoá phải bằng biện pháp an toàn, ngăn khôi phục trái phép (Luật 91, Điều 14 khoản 3). Cơ chế: xoá theo `customer_id` (race: 239 khách, 656 hàng) khỏi bảng và index; `erasure_lag_p99_s` = 1,365 s so với 20 ngày (≈ 1,3 triệu lần dư), ghost 0, nên nút thắt nằm ở quy trình (xác minh danh tính, đối chiếu ngoại lệ với pháp chế, sổ xoá áp lên bản sao lưu), không phải ở kỹ thuật. Xoá vật lý: VACUUM đưa `dead_rows` về 0 (1,13 s với VectorChord; 41,6 s với `halfvec`) nhưng index không thu nhỏ (404,3 MB trước và sau); Qdrant dọn bằng optimizer (một lần chạy ghi `status=yellow`, 3 segment, 547 MB rồi về 2 segment, 405 MB). Bản sao lưu vẫn chứa dữ liệu đã xoá cho đến khi luân chuyển, nên cần sổ xoá để áp lại sau khi phục hồi. Được giữ lại hồ sơ khi: không phải xoá theo yêu cầu nếu thuộc Điều 19 (Điều 14 khoản 2), ví dụ phòng, chống tội phạm và vi phạm pháp luật hoặc bảo vệ lợi ích chính đáng, nhưng ngân hàng phải chứng minh căn cứ và lập cơ chế giám sát (Điều 19 khoản 1 điểm a, b và khoản 2); hoặc đang trong thời hạn lưu trữ theo luật (Điều 14 khoản 1 điểm c). Nếu không xoá được thì phải thông báo chủ thể (Điều 14 khoản 5). Vector nằm ở bảng, index, WAL, replica và bản sao lưu; chỉ giữ ở nơi có căn cứ lưu trữ. Pháp chế cần xác nhận từng ca.
4. **Vận hành theo TT 09/2020.** Đề xuất xếp hệ thống cấp độ ≥ 3 (luồng phê duyệt thẻ, dữ liệu nhạy cảm; cần xác nhận bằng hồ sơ cấp độ chính thức). Phân loại thông tin: vector sinh từ giao dịch, gắn với `customer_id`, nên xếp là thông tin cá nhân (TT 09/2020, Điều 4 khoản 3), và nếu ngân hàng phân loại lịch sử giao dịch là thông tin bí mật thì xếp theo khoản 4; vì vậy áp dụng yêu cầu mã hoá khi lưu theo Điều 8 khoản 3, thực hiện bằng mã hoá đĩa/volume (pgvector không có TDE riêng) và TLS khi truyền. Sao lưu (Điều 22): tự động, dữ liệu phát sinh được sao lưu trong 24 giờ, bản ngoài đặt tách biệt từ ngày làm việc kế tiếp, kiểm tra phục hồi tối thiểu mỗi năm. Nhật ký (Điều 26): ghi mọi lần xoá theo `customer_id` và mọi truy cập bằng role đặc quyền (không ghi vector hay dữ liệu nhạy cảm vào log). Tài khoản và phân quyền (Điều 28 khoản 1 điểm b, c, d; Điều 30 khoản 3): mỗi tài khoản gắn một người dùng, tài khoản dịch vụ do một cá nhân quản lý và giới hạn quyền (`analyst` thường; `etl_job` nằm trong danh sách audit). Thêm Qdrant thì phải làm thêm: xếp cấp độ và hồ sơ, cập nhật hồ sơ đánh giá tác động xử lý dữ liệu (Luật 91/2025/QH15, Điều 21, 22 khoản 2 điểm c), quy trình sao lưu và phục hồi snapshot, log, quản lý khoá API và phân vùng mạng; nếu thuê ngoài thì hợp đồng bên xử lý (Luật 91/2025/QH15, Điều 37 khoản 2). Dùng lại Postgres thì kế thừa các điều khiển đã có.
5. **Rollback.** Triển khai sau cờ tính năng, chạy bóng (shadow) trước. Rollback là tắt cờ để luồng phê duyệt quay về quy tắc hiện có, không phụ thuộc bước tra vector. Thời gian rollback chưa đo trong lab, cần diễn tập. Không nên coi quét exact là phương án dự phòng: p99 29,06 ms trên 70 119 dòng (B3c) đã vượt 25 ms. Dựng lại index mất 23,6–56,2 s cho 95 000 vector (`results/sweep.csv` và `results/state.json`), tăng theo số vector, chưa đo ở quy mô thật.
6. **Giới hạn của bằng chứng.**
   - Dữ liệu và quy mô: dùng Cohere 100K (đoạn văn Wikipedia, không phải giao dịch) làm proxy độ khó, PaySim 70 119 dòng, một máy ≈ 3,8 core.
   - Số lần đo: chỉ 1 lượt đua; QPS lặp lại dao động ≈ 3 lần (B2), nên khác biệt dưới ≈ 1 100 QPS chưa đáng tin. Lượt đua có khởi động nguội; các lần chạy Qdrant ghi 16 `errors` ("client ready after the measurement window started"), có thể là lỗi của harness đo.
   - Thiếu số đo: chưa đo catch@1% cho VectorChord và Qdrant; lọc chi nhánh (Phần C) đo trên pgvector HNSW, không phải VectorChord.
   - Độ trôi: luồng insert cùng phân phối với dữ liệu gốc nên lab không đo độ trôi tâm cụm IVF (GUIDE mục 2.2), dù `fraud_rate_by_week` tăng từ 0,00225 lên 0,02815 (B3d); tải đóng (closed loop) nên đánh giá đuôi thấp hơn thực tế.
   - Pháp lý: số điều theo `LEGAL_NOTES.md`; riêng Luật 91/2025/QH15 tôi đọc từ bản trình Quốc hội nên cần đối chiếu số điều với bản ký ban hành; chưa kiểm tra đầy đủ văn bản sửa đổi TT 09/2020 (có TT 50/2024/TT-NHNN và dự thảo thay thế). Đây không phải tư vấn pháp lý.

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: Dùng IDE Antigravity để đọc cách làm bài lab, AI giúp đưa ra các câu lệnh để tôi tự chạy, tự kiểm chứng kết quả và cuối cùng là tự ghi lại report.
