# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Trần Việt Thịnh· MSSV: 2A202603661 · Mã học viên (`--team`): _(điền)_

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

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: _(điền)_

`insert_lag_p99_s`: _(điền)_ · `erasure_lag_p99_s`: _(điền)_ · `write_ratio`: _(điền)_

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. _(điền)_
2. _(điền)_
3. _(điền)_
4. _(điền)_
5. _(điền)_

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): _(điền)_

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): _(điền)_
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): _(điền)_
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): _(điền)_
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): _(điền)_
5. **Rollback** (cách quay lại và thời gian): _(điền)_
6. **Giới hạn của bằng chứng**: _(điền)_

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: _(điền)_
