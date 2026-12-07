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

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: _(điền)_
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: _(điền)_
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: _(điền)_
- **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: _(điền)_
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: _(điền)_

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
