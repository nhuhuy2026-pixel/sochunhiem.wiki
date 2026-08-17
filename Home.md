<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tiện Ích Quản Lý Sổ Chủ Nhiệm - Chuyên Nghiệp</title>
    <style>
        /* Tùy chỉnh biến màu sắc và font chữ */
        :root {
            --primary-dark: #003366; 
            --primary-light: #00509e;
            --bg-color: #f4f7f6;
            --white: #ffffff;
            --shadow-3d: 0 8px 20px rgba(0, 0, 0, 0.15), 0 3px 6px rgba(0, 0, 0, 0.1);
            --border-radius: 8px;
            --input-border: #ccd1d9;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Times New Roman', Times, serif; }
        body { background-color: var(--bg-color); color: #333; display: flex; flex-direction: column; min-height: 100vh; font-size: 16px;}

        /* Header UI */
        .no-print header { background-color: var(--primary-dark); color: var(--white); padding: 20px; text-align: center; box-shadow: var(--shadow-3d); z-index: 10; position: relative;}
        .no-print header h1 { font-size: 24px; text-transform: uppercase; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;}
        .author-tag { position: absolute; right: 20px; top: 50%; transform: translateY(-50%); font-style: italic; font-size: 14px; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; opacity: 0.8;}

        /* Navbar / Tabs */
        .tabs { display: flex; flex-wrap: wrap; justify-content: center; background-color: var(--primary-light); padding: 10px; gap: 10px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); }
        .tab-btn { background-color: transparent; color: var(--white); border: 1px solid rgba(255,255,255,0.3); padding: 10px 15px; font-weight: bold; cursor: pointer; border-radius: 4px; transition: all 0.3s ease; font-family: 'Segoe UI', sans-serif;}
        .tab-btn:hover, .tab-btn.active { background-color: var(--white); color: var(--primary-dark); border-color: var(--white); transform: translateY(-2px); }

        main.no-print { flex: 1; padding: 20px; max-width: 1200px; margin: 0 auto; width: 100%; }

        .card { background: var(--white); border-top: 5px solid var(--primary-dark); border-radius: var(--border-radius); padding: 25px; box-shadow: var(--shadow-3d); margin-bottom: 25px; display: none; animation: fadeIn 0.4s ease-in-out; }
        .card.active { display: block; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

        .card-title { color: var(--primary-dark); margin-bottom: 20px; padding-bottom: 10px; border-bottom: 2px solid #eee; font-size: 20px; font-family: 'Segoe UI', sans-serif;}
        
        .form-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; margin-bottom: 20px; }
        .form-group { display: flex; flex-direction: column; margin-bottom: 15px;}
        .form-group label { font-weight: bold; margin-bottom: 8px; color: #444; }
        
        input, select, textarea { width: 100%; padding: 10px; border: 1px solid var(--input-border); border-radius: 4px; font-size: 16px; transition: all 0.3s; font-family: 'Times New Roman', serif; }
        input:focus, select:focus, textarea:focus { outline: none; border-color: var(--primary-dark); box-shadow: 0 0 0 3px rgba(0, 51, 102, 0.1); }
        ::placeholder { color: #999; font-style: italic; }

        table { width: 100%; border-collapse: collapse; margin-top: 15px; margin-bottom: 15px;}
        th, td { border: 1px solid #333; padding: 10px; text-align: left; }
        th { background-color: var(--primary-dark); color: var(--white); text-align: center;}
        td input, td select { padding: 5px; border: none; background: transparent; width: 100%; box-shadow: none; font-size: 16px;}
        td input:focus, td select:focus { background: #fff; box-shadow: 0 0 5px rgba(0,51,102,0.2) inset; }

        .btn { padding: 10px 20px; font-size: 16px; font-weight: bold; border: none; border-radius: 4px; cursor: pointer; color: white; transition: 0.3s; font-family: 'Segoe UI', sans-serif; display: inline-flex; align-items: center; justify-content: center; gap: 5px;}
        .btn-primary { background-color: var(--primary-dark); }
        .btn-success { background-color: #28a745; }
        .btn-danger { background-color: #dc3545; }
        .btn:hover { filter: brightness(1.1); transform: translateY(-2px); }

        .floating-save { position: fixed; bottom: 30px; right: 30px; z-index: 1000; padding: 15px 30px; font-size: 18px; box-shadow: 0 4px 15px rgba(0,0,0,0.3); border-radius: 50px; }

        /* Toast Message */
        #toast { visibility: hidden; min-width: 250px; background-color: #28a745; color: #fff; text-align: center; border-radius: 5px; padding: 16px; position: fixed; z-index: 2000; left: 50%; bottom: 30px; transform: translateX(-50%); font-size: 17px; box-shadow: 0px 4px 10px rgba(0,0,0,0.2); }
        #toast.show { visibility: visible; animation: fadein 0.5s, fadeout 0.5s 2.5s; }
        @keyframes fadein { from {bottom: 0; opacity: 0;} to {bottom: 30px; opacity: 1;} }
        @keyframes fadeout { from {bottom: 30px; opacity: 1;} to {bottom: 0; opacity: 0;} }

        /* Vùng in PDF */
        #print-area { display: none; background: white; padding: 2cm; }
        
        @media print {
            .no-print { display: none !important; }
            body { background: white; color: black; }
            #print-area { display: block; font-size: 14pt; line-height: 1.5; }
            .page-break { page-break-before: always; }
            .print-title { text-align: center; font-weight: bold; font-size: 18pt; margin: 20px 0; text-transform: uppercase; }
            .print-center { text-align: center; }
            .print-bold { font-weight: bold; }
            .print-table { width: 100%; border-collapse: collapse; margin-top: 10px; }
            .print-table th, .print-table td { border: 1px solid black; padding: 8px; }
            .print-table th { background-color: #f0f0f0; color: black; }
            .section-title { font-weight: bold; text-transform: uppercase; margin-top: 20px; text-decoration: underline;}
            
            /* Căn lề chuẩn A4 */
            @page { size: A4; margin: 20mm; }
        }
    </style>
</head>
<body>

    <!-- GIAO DIỆN WEB -->
    <div class="no-print">
        <header>
            <h1>Tiện Ích Quản Lý Sổ Chủ Nhiệm</h1>
            <div class="author-tag">Phát triển bởi thầy Đinh Như Huy</div>
        </header>

        <div class="tabs">
            <button class="tab-btn active" onclick="openTab('tab1')">1. Thông Tin & Nội Quy</button>
            <button class="tab-btn" onclick="openTab('tab2')">2. DS Lớp & Tổ</button>
            <button class="tab-btn" onclick="openTab('tab3')">3. Sơ Đồ & Cán Sự</button>
            <button class="tab-btn" onclick="openTab('tab4')">4. Kế Hoạch GD</button>
            <button class="tab-btn" onclick="openTab('tab5')">5. KH Tháng & Sơ Kết</button>
            <button class="tab-btn" onclick="openTab('tab6')">6. KQ Học Tập & Thu Chi</button>
            <button class="tab-btn" style="background:#28a745;" onclick="openTab('tab7')">7. Xuất PDF</button>
        </div>

        <main class="no-print">
            <!-- TAB 1: THÔNG TIN CHUNG & NỘI QUY -->
            <div id="tab1" class="card active">
                <h2 class="card-title">PHẦN I: THÔNG TIN CHUNG</h2>
                <div class="form-grid">
                    <div class="form-group"><label>Trường</label><input type="text" id="truong" value="THPT..."></div>
                    <div class="form-group"><label>Tên Lớp</label><input type="text" id="tenLop" placeholder="VD: 12A1"></div>
                    <div class="form-group"><label>Năm học</label><input type="text" id="namHoc" value="2026 - 2027"></div>
                    <div class="form-group"><label>Giáo viên chủ nhiệm</label><input type="text" id="gvcn" placeholder="Họ và tên..."></div>
                </div>
                
                <h2 class="card-title" style="margin-top:20px;">NỘI QUY NHÀ TRƯỜNG / LỚP HỌC</h2>
                <div class="form-group">
                    <textarea id="noiQuy" rows="8" placeholder="Dán nội quy trường/lớp vào đây..."></textarea>
                </div>

                <h2 class="card-title" style="margin-top:20px;">DANH SÁCH GIÁO VIÊN BỘ MÔN</h2>
                <table id="tblGvbm">
                    <tr><th>Môn học</th><th>Họ và tên Giáo viên</th><th>Ghi chú</th><th>Xóa</th></tr>
                    <tr><td>Toán</td><td><input type="text"></td><td><input type="text"></td><td style="text-align:center"><button class="btn btn-danger" onclick="deleteRow(this)">X</button></td></tr>
                    <tr><td>Ngữ Văn</td><td><input type="text"></td><td><input type="text"></td><td style="text-align:center"><button class="btn btn-danger" onclick="deleteRow(this)">X</button></td></tr>
                    <tr><td>Tiếng Anh</td><td><input type="text"></td><td><input type="text"></td><td style="text-align:center"><button class="btn btn-danger" onclick="deleteRow(this)">X</button></td></tr>
                </table>
                <button class="btn btn-primary" onclick="addGvbmRow()">+ Thêm môn học</button>
            </div>

            <!-- TAB 2: DANH SÁCH HỌC SINH & CHIA TỔ -->
            <div id="tab2" class="card">
                <h2 class="card-title">PHẦN II: DANH SÁCH HỌC SINH THEO TỔ</h2>
                <p style="margin-bottom: 10px;"><i>Hướng dẫn: Copy cột Họ và Tên từ Excel dán vào ô dưới đây, mỗi tên 1 dòng. Sau đó nhấn "Tạo Danh Sách" để phân tổ.</i></p>
                <div class="form-group">
                    <textarea id="rawStudents" rows="5" placeholder="Nguyễn Văn A&#10;Trần Thị B..."></textarea>
                </div>
                <button class="btn btn-primary" onclick="generateStudentList()">⚙️ Tạo Danh Sách & Phân Tổ</button>

                <div id="studentTableContainer" style="margin-top: 20px; display: none;">
                    <table>
                        <thead>
                            <tr>
                                <th style="width: 50px;">STT</th>
                                <th>Họ và Tên Học Sinh</th>
                                <th style="width: 150px;">Phân Tổ</th>
                            </tr>
                        </thead>
                        <tbody id="studentTbody"></tbody>
                    </table>
                </div>
            </div>

            <!-- TAB 3: SƠ ĐỒ LỚP & BAN CÁN SỰ -->
            <div id="tab3" class="card">
                <h2 class="card-title">SƠ ĐỒ LỚP</h2>
                <div class="form-group">
                    <label>Tải lên ảnh sơ đồ lớp (File ảnh .jpg, .png)</label>
                    <input type="file" id="uploadMap" accept="image/*" onchange="previewMap(event)">
                    <div style="margin-top: 10px; text-align: center; border: 1px dashed #ccc; padding: 10px;">
                        <img id="mapPreview" style="max-width: 100%; max-height: 400px; display: none; margin: 0 auto;">
                        <p id="mapPlaceholder" style="color:#999;">Chưa có ảnh sơ đồ</p>
                    </div>
                </div>

                <h2 class="card-title" style="margin-top: 20px;">BAN CÁN SỰ LỚP</h2>
                <p style="color:red; font-size:14px; margin-bottom:10px;">* Lưu ý: Phải "Tạo danh sách" ở Tab 2 trước thì mới có tên để chọn ở đây.</p>
                <div class="form-grid">
                    <div class="form-group"><label>Lớp trưởng</label><select id="lopTruong"><option>-- Chọn HS --</option></select></div>
                    <div class="form-group"><label>Lớp phó Học tập</label><select id="lpht"><option>-- Chọn HS --</option></select></div>
                    <div class="form-group"><label>Lớp phó Kỷ luật/Lao động</label><select id="lpkl"><option>-- Chọn HS --</option></select></div>
                    <div class="form-group"><label>Lớp phó Văn thể mỹ</label><select id="lpvtm"><option>-- Chọn HS --</option></select></div>
                    <div class="form-group"><label>Bí thư Chi đoàn</label><select id="biThu"><option>-- Chọn HS --</option></select></div>
                    <div class="form-group"><label>Trưởng ban ĐD CMHS</label><input type="text" id="phuhuynh" placeholder="Họ tên PH & SĐT"></div>
                </div>
            </div>

            <!-- TAB 4: KẾ HOẠCH GIÁO DỤC -->
            <div id="tab4" class="card">
                <h2 class="card-title">PHẦN III: KẾ HOẠCH GIÁO DỤC NĂM HỌC</h2>
                
                <h3 style="margin: 15px 0;">1. Tình hình lớp</h3>
                <div class="form-grid">
                    <div class="form-group"><label>Tổng số HS</label><input type="number" id="tsHS"></div>
                    <div class="form-group"><label>Nam / Nữ</label><input type="text" id="namNu" placeholder="VD: 15 Nam / 20 Nữ"></div>
                    <div class="form-group"><label>Đoàn viên</label><input type="number" id="doanVien"></div>
                    <div class="form-group"><label>Lưu ban</label><input type="number" id="luuBan" value="0"></div>
                </div>
                <div class="form-group"><label>Thuận lợi</label><textarea id="thuanLoi" rows="3"></textarea></div>
                <div class="form-group"><label>Khó khăn</label><textarea id="khoKhan" rows="3"></textarea></div>

                <h3 style="margin: 15px 0;">2. Kế hoạch thực hiện</h3>
                
                <h4 style="color:var(--primary-dark)">I. Hạnh kiểm (Rèn luyện)</h4>
                <div class="form-group"><label>Mục đích yêu cầu</label><textarea id="hkYeuCau" rows="2"></textarea></div>
                <div class="form-group"><label>Chỉ tiêu</label><input type="text" id="hkChiTieu" placeholder="Tốt: ...%, Khá: ...%"></div>
                <div class="form-group"><label>Biện pháp chính</label><textarea id="hkBienPhap" rows="2"></textarea></div>

                <h4 style="color:var(--primary-dark); margin-top:15px;">II. Học lực</h4>
                <div class="form-group"><label>Yêu cầu</label><textarea id="hlYeuCau" rows="2"></textarea></div>
                <div class="form-group"><label>Chỉ tiêu</label><input type="text" id="hlChiTieu" placeholder="Giỏi/Tốt: ...%, Khá: ...%"></div>
                <div class="form-group"><label>Biện pháp</label><textarea id="hlBienPhap" rows="2"></textarea></div>

                <h4 style="color:var(--primary-dark); margin-top:15px;">III. Giáo dục Trải nghiệm, Hướng nghiệp</h4>
                <div class="form-group"><label>Yêu cầu</label><input type="text" id="hnYeuCau"></div>
                <div class="form-group"><label>Chỉ tiêu & Biện pháp</label><textarea id="hnBienPhap" rows="2"></textarea></div>

                <h4 style="color:var(--primary-dark); margin-top:15px;">IV. Chỉ tiêu toàn diện cuối năm</h4>
                <div class="form-group"><textarea id="chiTieuChung" rows="3" placeholder="Danh hiệu lớp, phong trào thi đua..."></textarea></div>
            </div>

            <!-- TAB 5: KẾ HOẠCH THÁNG & SƠ KẾT -->
            <div id="tab5" class="card">
                <h2 class="card-title">KẾ HOẠCH THÁNG & ĐÁNH GIÁ SƠ KẾT</h2>
                <div class="form-group">
                    <label>Chọn mốc thời gian để điền kế hoạch/sơ kết:</label>
                    <select id="chonThang" style="width: 100%; max-width: 400px; font-weight: bold; background: #eef2f7;" onchange="switchPeriod()">
                        <optgroup label="HỌC KÌ 1">
                            <option value="Tháng 9">Tháng 9</option>
                            <option value="Tháng 10">Tháng 10</option>
                            <option value="Tháng 11">Tháng 11</option>
                            <option value="Tháng 12">Tháng 12</option>
                            <option value="Tháng 1 (HK1)">Tháng 1 (đến giữa T1/2027)</option>
                            <option value="Sơ kết Học kì 1" style="font-weight: bold; color: blue;">► Sơ kết Học kì 1</option>
                        </optgroup>
                        <optgroup label="HỌC KÌ 2 (Từ 19/01/2027 - 31/05/2027)">
                            <option value="Tháng 1 (HK2)">Tháng 1 (từ 19/01/2027)</option>
                            <option value="Tháng 2">Tháng 2</option>
                            <option value="Tháng 3">Tháng 3</option>
                            <option value="Tháng 4">Tháng 4</option>
                            <option value="Tháng 5">Tháng 5</option>
                            <option value="Tổng kết Học kì 2 & Năm học" style="font-weight: bold; color: red;">► Tổng kết Học kì 2 & Năm học</option>
                        </optgroup>
                    </select>
                </div>

                <!-- Form nhập liệu cho Kế hoạch tháng -->
                <div id="form-thang">
                    <div class="form-group">
                        <label>1. Nội dung trọng tâm trong tháng:</label>
                        <textarea id="ndThang" rows="3" placeholder="Ví dụ: Ổn định nề nếp, Đại hội Chi đoàn..."></textarea>
                    </div>

                    <h3 style="margin-bottom: 10px;">2. Sơ kết hàng tuần trong tháng</h3>
                    <div style="overflow-x: auto;">
                        <table id="tblTuan">
                            <tr>
                                <th style="width: 30%;">Tiêu chí</th>
                                <th>Tuần 1</th><th>Tuần 2</th><th>Tuần 3</th><th>Tuần 4</th>
                            </tr>
                            <tr><td>Đi trễ / Vắng</td>
                                <td><input type="text" id="t1_v"></td><td><input type="text" id="t2_v"></td><td><input type="text" id="t3_v"></td><td><input type="text" id="t4_v"></td></tr>
                            <tr><td>Vi phạm nề nếp (Đồng phục, đt...)</td>
                                <td><input type="text" id="t1_n"></td><td><input type="text" id="t2_n"></td><td><input type="text" id="t3_n"></td><td><input type="text" id="t4_n"></td></tr>
                            <tr><td>Điểm Tốt / Xấu</td>
                                <td><input type="text" id="t1_d"></td><td><input type="text" id="t2_d"></td><td><input type="text" id="t3_d"></td><td><input type="text" id="t4_d"></td></tr>
                            <tr><td>Xếp loại Tuần</td>
                                <td><input type="text" id="t1_x"></td><td><input type="text" id="t2_x"></td><td><input type="text" id="t3_x"></td><td><input type="text" id="t4_x"></td></tr>
                        </table>
                    </div>
                </div>

                <!-- Form nhập liệu cho Sơ kết / Tổng kết -->
                <div id="form-soket" style="display: none;">
                    <div class="form-group">
                        <label>1. Đánh giá Học lực & Hạnh kiểm:</label>
                        <textarea id="skHocLuc" rows="3" placeholder="Đánh giá chung tình hình học tập, nề nếp đạo đức..."></textarea>
                    </div>
                    <div class="form-group">
                        <label>2. Các phong trào (Ưu điểm / Khuyết điểm):</label>
                        <textarea id="skPhongTrao" rows="4" placeholder="Kể tên các phong trào đã tham gia, ưu điểm, hạn chế cần khắc phục..."></textarea>
                    </div>
                    <div class="form-group">
                        <label>3. Phương hướng sắp tới:</label>
                        <textarea id="skPhuongHuong" rows="3" placeholder="Đề ra phương hướng cho học kì/năm học tới..."></textarea>
                    </div>
                </div>
            </div>

            <!-- TAB 6: KẾT QUẢ HỌC TẬP & THU CHI -->
            <div id="tab6" class="card">
                <h2 class="card-title">KẾT QUẢ HỌC TẬP CUỐI KÌ/NĂM</h2>
                <p style="font-size: 14px; color: #666; margin-bottom: 10px;">* Hệ thống tự động lấy danh sách từ Tab 2.</p>
                <div style="overflow-x: auto; max-height: 500px; overflow-y: auto; margin-bottom: 30px;">
                    <table id="tblKqht">
                        <thead>
                            <tr>
                                <th style="width: 50px;">STT</th>
                                <th>Họ và Tên</th>
                                <th>Điểm TB / Học lực</th>
                                <th>Hạnh kiểm</th>
                                <th>Ghi chú (Danh hiệu)</th>
                            </tr>
                        </thead>
                        <tbody id="kqhtTbody">
                            <tr><td colspan="5" style="text-align: center; color: #999;">Vui lòng "Tạo danh sách" ở Tab 2 trước.</td></tr>
                        </tbody>
                    </table>
                </div>

                <h2 class="card-title">CÁC KHOẢN THU / CHI CỦA HỌC SINH (QUỸ LỚP)</h2>
                <div style="overflow-x: auto;">
                    <table id="tblThuChi">
                        <thead>
                            <tr>
                                <th style="width: 100px;">Ngày tháng</th>
                                <th>Nội dung Thu / Chi</th>
                                <th>Số tiền Thu</th>
                                <th>Số tiền Chi</th>
                                <th>Tồn quỹ</th>
                                <th style="width: 60px;">Xóa</th>
                            </tr>
                        </thead>
                        <tbody id="thuChiTbody">
                            <tr>
                                <td><input type="text" placeholder="dd/mm/yyyy"></td>
                                <td><input type="text"></td>
                                <td><input type="text" oninput="tinhTonQuy()"></td>
                                <td><input type="text" oninput="tinhTonQuy()"></td>
                                <td><input type="text" readonly style="background: #f0f0f0;"></td>
                                <td style="text-align:center"><button class="btn btn-danger" onclick="deleteRow(this); tinhTonQuy()">X</button></td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <button class="btn btn-primary" onclick="addThuChiRow()">+ Thêm dòng</button>
            </div>

            <!-- TAB 7: XUẤT FILE -->
            <div id="tab7" class="card">
                <h2 class="card-title">XUẤT SỔ CHỦ NHIỆM CHUẨN ĐỊNH DẠNG</h2>
                <p style="margin-bottom: 20px; line-height: 1.6;">
                    Hệ thống sẽ tổng hợp TOÀN BỘ dữ liệu thầy/cô đã nhập ở tất cả các tab (bao gồm cả 10 tháng, sơ kết, tổng kết, kết quả học tập, quỹ lớp) để dàn trang thành một cuốn Sổ Chủ Nhiệm hoàn chỉnh.
                    <br><br><b>Hướng dẫn:</b>
                    <br>1. Hãy chắc chắn đã nhấn nút <b>"LƯU DỮ LIỆU"</b> góc dưới phải màn hình.
                    <br>2. Nhấn nút <b>"In / Lưu file PDF"</b> bên dưới.
                    <br>3. Cửa sổ In sẽ hiện ra. Tại mục <b>Destination (Máy in)</b>, chọn <b>"Save as PDF" (Lưu dưới dạng PDF)</b>.
                    <br>4. Nhấn Save (Lưu).
                </p>
                <div style="text-align: center;">
                    <button class="btn btn-success" style="padding: 15px 40px; font-size: 18px;" onclick="prepareAndPrint()">🖨️ IN / LƯU TOÀN BỘ SỔ CHỦ NHIỆM (PDF)</button>
                </div>
            </div>
        </main>
    </div>

    <!-- Nút LƯU DỮ LIỆU Floating -->
    <button class="btn btn-success floating-save no-print" onclick="saveData()">💾 LƯU DỮ LIỆU</button>
    <div id="toast">Đã lưu dữ liệu thành công!</div>

    <!-- GIAO DIỆN IN PDF (ẨN TRÊN WEB, CHỈ HIỆN KHI IN) -->
    <div id="print-area">
        <!-- Trang 1: Bìa -->
        <div class="print-center print-bold" style="font-size: 16pt;" id="p-truong">TRƯỜNG...</div>
        <div style="height: 150px;"></div>
        <div class="print-center print-bold" style="font-size: 36pt;">SỔ CHỦ NHIỆM</div>
        <div style="height: 50px;"></div>
        <div class="print-center" style="font-size: 18pt;">LỚP: <span id="p-lop" class="print-bold">......</span></div>
        <div class="print-center" style="font-size: 18pt;">NĂM HỌC: <span id="p-nam" class="print-bold">......</span></div>
        <div style="height: 100px;"></div>
        <div class="print-center" style="font-size: 18pt;">Giáo viên chủ nhiệm: <span id="p-gvcn" class="print-bold">......</span></div>
        
        <div class="page-break"></div>

        <!-- Trang 2: Nội quy -->
        <div class="print-title">NỘI QUY NHÀ TRƯỜNG / LỚP HỌC</div>
        <div id="p-noiquy" style="white-space: pre-line;"></div>

        <div class="page-break"></div>

        <!-- Trang 3: GVBM & Cán sự, Sơ đồ -->
        <div class="print-title">DANH SÁCH GIÁO VIÊN BỘ MÔN</div>
        <table class="print-table" id="p-tblGvbm"></table>

        <div class="section-title">BAN CÁN SỰ LỚP</div>
        <ul>
            <li>Lớp trưởng: <span id="p-lt" class="print-bold"></span></li>
            <li>Lớp phó học tập: <span id="p-lpht" class="print-bold"></span></li>
            <li>Lớp phó kỷ luật/lao động: <span id="p-lpkl" class="print-bold"></span></li>
            <li>Lớp phó VTM: <span id="p-lpvtm" class="print-bold"></span></li>
            <li>Bí thư chi đoàn: <span id="p-bt" class="print-bold"></span></li>
            <li>Đại diện CMHS: <span id="p-ph" class="print-bold"></span></li>
        </ul>

        <div class="section-title">SƠ ĐỒ LỚP</div>
        <div style="text-align: center; margin-top: 10px;">
            <img id="p-map" style="max-width: 100%; max-height: 500px; display: none;">
        </div>

        <div class="page-break"></div>

        <!-- Trang 4: DS Học sinh chia tổ -->
        <div class="print-title">DANH SÁCH HỌC SINH THEO TỔ</div>
        <div id="p-dsTo"></div>

        <div class="page-break"></div>

        <!-- Trang 5: Kế hoạch GD -->
        <div class="print-title">PHẦN III: KẾ HOẠCH GIÁO DỤC NĂM HỌC</div>
        <div class="section-title">1. ĐẶC ĐIỂM TÌNH HÌNH LỚP</div>
        <p>- Sĩ số: <span id="p-siso"></span> (<span id="p-namnu"></span>). Đoàn viên: <span id="p-doan"></span>. Lưu ban: <span id="p-luuban"></span>.</p>
        <p class="print-bold">Thuận lợi:</p>
        <p id="p-thuanloi" style="white-space: pre-line;"></p>
        <p class="print-bold">Khó khăn:</p>
        <p id="p-khokhan" style="white-space: pre-line;"></p>

        <div class="section-title">2. KẾ HOẠCH THỰC HIỆN</div>
        <p class="print-bold">I. RÈN LUYỆN (HẠNH KIỂM)</p>
        <p>- Mục đích yêu cầu: <span id="p-hk1"></span></p>
        <p>- Chỉ tiêu: <span id="p-hk2"></span></p>
        <p>- Biện pháp: <span id="p-hk3"></span></p>

        <p class="print-bold" style="margin-top: 10px;">II. HỌC LỰC</p>
        <p>- Yêu cầu: <span id="p-hl1"></span></p>
        <p>- Chỉ tiêu: <span id="p-hl2"></span></p>
        <p>- Biện pháp: <span id="p-hl3"></span></p>

        <p class="print-bold" style="margin-top: 10px;">III. TRẢI NGHIỆM, HƯỚNG NGHIỆP, KỸ NĂNG SỐNG</p>
        <p>- Yêu cầu: <span id="p-hn1"></span></p>
        <p>- Chỉ tiêu & Biện pháp: <span id="p-hn2"></span></p>

        <p class="print-bold" style="margin-top: 10px;">IV. CHỈ TIÊU TOÀN DIỆN CUỐI NĂM</p>
        <p id="p-chitieu" style="white-space: pre-line;"></p>

        <!-- Container chứa các trang kế hoạch tháng, sơ kết, KQHT, Thu chi sinh động bằng JS -->
        <div id="p-dynamic-pages"></div>
    </div>

    <!-- JAVASCRIPT -->
    <script>
        // === KHAI BÁO CẤU TRÚC LƯU TRỮ ===
        const periodKeys = [
            "Tháng 9", "Tháng 10", "Tháng 11", "Tháng 12", "Tháng 1 (HK1)", "Sơ kết Học kì 1",
            "Tháng 1 (HK2)", "Tháng 2", "Tháng 3", "Tháng 4", "Tháng 5", "Tổng kết Học kì 2 & Năm học"
        ];
        
        let periodData = {};
        periodKeys.forEach(k => {
            periodData[k] = { 
                nd: "", t1v: "", t1n: "", t1d: "", t1x: "", t2v: "", t2n: "", t2d: "", t2x: "",
                t3v: "", t3n: "", t3d: "", t3x: "", t4v: "", t4n: "", t4d: "", t4x: "",
                skHocLuc: "", skPhongTrao: "", skPhuongHuong: ""
            };
        });

        let currentPeriod = "Tháng 9";
        let students = [];
        let mapDataUrl = "";

        // Chạy khi load trang
        window.onload = function() {
            loadData();
            switchPeriod(); // Cập nhật hiển thị form Tab 5
        }

        // === XỬ LÝ GIAO DIỆN CHUNG ===
        function openTab(tabId) {
            document.querySelectorAll('.card').forEach(c => c.classList.remove('active'));
            document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
            document.getElementById(tabId).classList.add('active');
            event.currentTarget.classList.add('active');
        }

        function deleteRow(btn) {
            let row = btn.parentNode.parentNode;
            row.parentNode.removeChild(row);
        }

        // === TAB 1: GVBM ===
        function addGvbmRow() {
            let table = document.getElementById("tblGvbm");
            let row = table.insertRow();
            row.innerHTML = `<td><input type="text" placeholder="Tên môn"></td><td><input type="text"></td><td><input type="text"></td><td style="text-align:center"><button class="btn btn-danger" onclick="deleteRow(this)">X</button></td>`;
        }

        // === TAB 2 & 6: DANH SÁCH HS ===
        function generateStudentList() {
            let raw = document.getElementById("rawStudents").value.trim();
            if(!raw) return alert("Vui lòng nhập tên học sinh!");
            
            let lines = raw.split('\n');
            students = lines.map(line => ({ name: line.trim(), to: "Tổ 1" })).filter(s => s.name !== "");
            
            renderStudentTable();
            updateOfficerDropdowns();
            renderKqhtTable(); // Cập nhật luôn sang tab Kết quả học tập
            document.getElementById("studentTableContainer").style.display = "block";
            alert("Đã tạo danh sách thành công! Mời thầy/cô chọn Tổ và bầu Cán sự.");
            saveData();
        }

        function renderStudentTable() {
            let tbody = document.getElementById("studentTbody");
            tbody.innerHTML = "";
            students.forEach((s, index) => {
                let tr = document.createElement("tr");
                tr.innerHTML = `
                    <td style="text-align:center">${index + 1}</td>
                    <td>${s.name}</td>
                    <td>
                        <select onchange="updateGroup(${index}, this.value)">
                            <option value="Tổ 1" ${s.to == 'Tổ 1' ? 'selected' : ''}>Tổ 1</option>
                            <option value="Tổ 2" ${s.to == 'Tổ 2' ? 'selected' : ''}>Tổ 2</option>
                            <option value="Tổ 3" ${s.to == 'Tổ 3' ? 'selected' : ''}>Tổ 3</option>
                            <option value="Tổ 4" ${s.to == 'Tổ 4' ? 'selected' : ''}>Tổ 4</option>
                        </select>
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }

        function updateGroup(index, val) { students[index].to = val; }

        function updateOfficerDropdowns() {
            let options = `<option value="">-- Chọn HS --</option>` + students.map(s => `<option value="${s.name}">${s.name}</option>`).join("");
            ['lopTruong', 'lpht', 'lpkl', 'lpvtm', 'biThu'].forEach(id => {
                let sel = document.getElementById(id);
                let currentVal = sel.value;
                sel.innerHTML = options;
                if(currentVal) sel.value = currentVal;
            });
        }

        // === TAB 3: ẢNH SƠ ĐỒ ===
        function previewMap(event) {
            let file = event.target.files[0];
            if (file) {
                let reader = new FileReader();
                reader.onload = function(e) {
                    mapDataUrl = e.target.result;
                    document.getElementById('mapPreview').src = mapDataUrl;
                    document.getElementById('mapPreview').style.display = 'block';
                    document.getElementById('mapPlaceholder').style.display = 'none';
                    saveData();
                }
                reader.readAsDataURL(file);
            }
        }

        // === TAB 5: QUẢN LÝ DỮ LIỆU CÁC THÁNG / SƠ KẾT ===
        function saveCurrentPeriodToMem() {
            let p = periodData[currentPeriod];
            if(!p) return;
            // Nếu là form sơ kết
            if (currentPeriod.includes("Sơ kết") || currentPeriod.includes("Tổng kết")) {
                p.skHocLuc = document.getElementById("skHocLuc").value;
                p.skPhongTrao = document.getElementById("skPhongTrao").value;
                p.skPhuongHuong = document.getElementById("skPhuongHuong").value;
            } else {
                p.nd = document.getElementById("ndThang").value;
                p.t1v = document.getElementById("t1_v").value; p.t1n = document.getElementById("t1_n").value; p.t1d = document.getElementById("t1_d").value; p.t1x = document.getElementById("t1_x").value;
                p.t2v = document.getElementById("t2_v").value; p.t2n = document.getElementById("t2_n").value; p.t2d = document.getElementById("t2_d").value; p.t2x = document.getElementById("t2_x").value;
                p.t3v = document.getElementById("t3_v").value; p.t3n = document.getElementById("t3_n").value; p.t3d = document.getElementById("t3_d").value; p.t3x = document.getElementById("t3_x").value;
                p.t4v = document.getElementById("t4_v").value; p.t4n = document.getElementById("t4_n").value; p.t4d = document.getElementById("t4_d").value; p.t4x = document.getElementById("t4_x").value;
            }
        }

        function loadPeriodFromMem(periodKey) {
            let p = periodData[periodKey];
            if(!p) return;
            if (periodKey.includes("Sơ kết") || periodKey.includes("Tổng kết")) {
                document.getElementById("skHocLuc").value = p.skHocLuc || "";
                document.getElementById("skPhongTrao").value = p.skPhongTrao || "";
                document.getElementById("skPhuongHuong").value = p.skPhuongHuong || "";
            } else {
                document.getElementById("ndThang").value = p.nd || "";
                document.getElementById("t1_v").value = p.t1v || ""; document.getElementById("t1_n").value = p.t1n || ""; document.getElementById("t1_d").value = p.t1d || ""; document.getElementById("t1_x").value = p.t1x || "";
                document.getElementById("t2_v").value = p.t2v || ""; document.getElementById("t2_n").value = p.t2n || ""; document.getElementById("t2_d").value = p.t2d || ""; document.getElementById("t2_x").value = p.t2x || "";
                document.getElementById("t3_v").value = p.t3v || ""; document.getElementById("t3_n").value = p.t3n || ""; document.getElementById("t3_d").value = p.t3d || ""; document.getElementById("t3_x").value = p.t3x || "";
                document.getElementById("t4_v").value = p.t4v || ""; document.getElementById("t4_n").value = p.t4n || ""; document.getElementById("t4_d").value = p.t4d || ""; document.getElementById("t4_x").value = p.t4x || "";
            }
        }

        function switchPeriod() {
            saveCurrentPeriodToMem(); // Lưu form cũ trước khi chuyển
            
            let sel = document.getElementById("chonThang").value;
            currentPeriod = sel;

            let isSummary = sel.includes("Sơ kết") || sel.includes("Tổng kết");
            document.getElementById("form-thang").style.display = isSummary ? "none" : "block";
            document.getElementById("form-soket").style.display = isSummary ? "block" : "none";

            loadPeriodFromMem(currentPeriod);
        }

        // === TAB 6: KẾT QUẢ HỌC TẬP & THU CHI ===
        function renderKqhtTable() {
            let tbody = document.getElementById("kqhtTbody");
            tbody.innerHTML = "";
            if (students.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" style="text-align: center; color: #999;">Vui lòng "Tạo danh sách" ở Tab 2 trước.</td></tr>`;
                return;
            }
            students.forEach((s, index) => {
                let tr = document.createElement("tr");
                tr.innerHTML = `
                    <td style="text-align:center">${index + 1}</td>
                    <td>${s.name}</td>
                    <td><input type="text" class="kqht-hl"></td>
                    <td><input type="text" class="kqht-hk"></td>
                    <td><input type="text" class="kqht-gc"></td>
                `;
                tbody.appendChild(tr);
            });
        }

        function addThuChiRow() {
            let tbody = document.getElementById("thuChiTbody");
            let tr = document.createElement("tr");
            tr.innerHTML = `
                <td><input type="text" placeholder="dd/mm/yyyy"></td>
                <td><input type="text"></td>
                <td><input type="text" class="tc-thu" oninput="tinhTonQuy()"></td>
                <td><input type="text" class="tc-chi" oninput="tinhTonQuy()"></td>
                <td><input type="text" class="tc-ton" readonly style="background: #f0f0f0;"></td>
                <td style="text-align:center"><button class="btn btn-danger" onclick="deleteRow(this); tinhTonQuy()">X</button></td>
            `;
            tbody.appendChild(tr);
        }

        function tinhTonQuy() {
            let tbody = document.getElementById("thuChiTbody");
            let tonHienTai = 0;
            for(let i=0; i<tbody.rows.length; i++) {
                let r = tbody.rows[i];
                let thu = parseFloat(r.cells[2].querySelector('input').value) || 0;
                let chi = parseFloat(r.cells[3].querySelector('input').value) || 0;
                tonHienTai = tonHienTai + thu - chi;
                r.cells[4].querySelector('input').value = tonHienTai;
            }
        }

        // === CHỨC NĂNG LƯU / TẢI DỮ LIỆU BẰNG LOCALSTORAGE ===
        function showToast(msg) {
            let t = document.getElementById("toast");
            t.innerText = msg;
            t.className = "show";
            setTimeout(function(){ t.className = t.className.replace("show", ""); }, 3000);
        }

        function saveData() {
            saveCurrentPeriodToMem(); // Lưu tháng hiện tại trên giao diện vào biến

            let data = {
                truong: document.getElementById("truong").value,
                tenLop: document.getElementById("tenLop").value,
                namHoc: document.getElementById("namHoc").value,
                gvcn: document.getElementById("gvcn").value,
                noiQuy: document.getElementById("noiQuy").value,
                
                // Tab 3
                lopTruong: document.getElementById("lopTruong").value,
                lpht: document.getElementById("lpht").value,
                lpkl: document.getElementById("lpkl").value,
                lpvtm: document.getElementById("lpvtm").value,
                biThu: document.getElementById("biThu").value,
                phuhuynh: document.getElementById("phuhuynh").value,
                mapDataUrl: mapDataUrl,
                
                // Tab 4
                tsHS: document.getElementById("tsHS").value, namNu: document.getElementById("namNu").value,
                doanVien: document.getElementById("doanVien").value, luuBan: document.getElementById("luuBan").value,
                thuanLoi: document.getElementById("thuanLoi").value, khoKhan: document.getElementById("khoKhan").value,
                hkYeuCau: document.getElementById("hkYeuCau").value, hkChiTieu: document.getElementById("hkChiTieu").value, hkBienPhap: document.getElementById("hkBienPhap").value,
                hlYeuCau: document.getElementById("hlYeuCau").value, hlChiTieu: document.getElementById("hlChiTieu").value, hlBienPhap: document.getElementById("hlBienPhap").value,
                hnYeuCau: document.getElementById("hnYeuCau").value, hnBienPhap: document.getElementById("hnBienPhap").value, chiTieuChung: document.getElementById("chiTieuChung").value,
                
                // Lưu object các tháng
                periodData: periodData,
                students: students,
                rawStudents: document.getElementById("rawStudents").value
            };

            // Lưu bảng GVBM
            let gvTable = document.getElementById("tblGvbm");
            data.gvbm = [];
            for(let i=1; i<gvTable.rows.length; i++) {
                let r = gvTable.rows[i];
                let mon = r.cells[0].innerText || r.cells[0].querySelector('input')?.value || "";
                let gv = r.cells[1].querySelector('input').value;
                let gc = r.cells[2].querySelector('input').value;
                if(mon || gv) data.gvbm.push({mon, gv, gc});
            }

            // Lưu bảng KQHT
            let kqhtTbody = document.getElementById("kqhtTbody");
            data.kqht = [];
            if(students.length > 0) {
                for(let i=0; i<kqhtTbody.rows.length; i++) {
                    let r = kqhtTbody.rows[i];
                    data.kqht.push({
                        hl: r.cells[2].querySelector('input').value,
                        hk: r.cells[3].querySelector('input').value,
                        gc: r.cells[4].querySelector('input').value
                    });
                }
            }

            // Lưu bảng Thu Chi
            let tcTbody = document.getElementById("thuChiTbody");
            data.thuChi = [];
            for(let i=0; i<tcTbody.rows.length; i++) {
                let r = tcTbody.rows[i];
                data.thuChi.push({
                    ngay: r.cells[0].querySelector('input').value,
                    nd: r.cells[1].querySelector('input').value,
                    thu: r.cells[2].querySelector('input').value,
                    chi: r.cells[3].querySelector('input').value,
                    ton: r.cells[4].querySelector('input').value
                });
            }

            localStorage.setItem("soChuNhiemData", JSON.stringify(data));
            showToast("Đã lưu dữ liệu thành công!");
        }

        function loadData() {
            let saved = localStorage.getItem("soChuNhiemData");
            if(!saved) return;
            
            try {
                let data = JSON.parse(saved);
                
                document.getElementById("truong").value = data.truong || "";
                document.getElementById("tenLop").value = data.tenLop || "";
                document.getElementById("namHoc").value = data.namHoc || "";
                document.getElementById("gvcn").value = data.gvcn || "";
                document.getElementById("noiQuy").value = data.noiQuy || "";

                document.getElementById("tsHS").value = data.tsHS || ""; document.getElementById("namNu").value = data.namNu || "";
                document.getElementById("doanVien").value = data.doanVien || ""; document.getElementById("luuBan").value = data.luuBan || "";
                document.getElementById("thuanLoi").value = data.thuanLoi || ""; document.getElementById("khoKhan").value = data.khoKhan || "";
                document.getElementById("hkYeuCau").value = data.hkYeuCau || ""; document.getElementById("hkChiTieu").value = data.hkChiTieu || ""; document.getElementById("hkBienPhap").value = data.hkBienPhap || "";
                document.getElementById("hlYeuCau").value = data.hlYeuCau || ""; document.getElementById("hlChiTieu").value = data.hlChiTieu || ""; document.getElementById("hlBienPhap").value = data.hlBienPhap || "";
                document.getElementById("hnYeuCau").value = data.hnYeuCau || ""; document.getElementById("hnBienPhap").value = data.hnBienPhap || ""; document.getElementById("chiTieuChung").value = data.chiTieuChung || "";

                if(data.mapDataUrl) {
                    mapDataUrl = data.mapDataUrl;
                    document.getElementById('mapPreview').src = mapDataUrl;
                    document.getElementById('mapPreview').style.display = 'block';
                    document.getElementById('mapPlaceholder').style.display = 'none';
                }

                if(data.rawStudents) document.getElementById("rawStudents").value = data.rawStudents;
                if(data.students && data.students.length > 0) {
                    students = data.students;
                    renderStudentTable();
                    updateOfficerDropdowns();
                    document.getElementById("studentTableContainer").style.display = "block";
                }

                document.getElementById("lopTruong").value = data.lopTruong || "";
                document.getElementById("lpht").value = data.lpht || "";
                document.getElementById("lpkl").value = data.lpkl || "";
                document.getElementById("lpvtm").value = data.lpvtm || "";
                document.getElementById("biThu").value = data.biThu || "";
                document.getElementById("phuhuynh").value = data.phuhuynh || "";

                // Khôi phục GVBM
                if(data.gvbm && data.gvbm.length > 0) {
                    let gvTable = document.getElementById("tblGvbm");
                    while(gvTable.rows.length > 1) gvTable.deleteRow(1); // clear default
                    data.gvbm.forEach(item => {
                        let r = gvTable.insertRow();
                        r.innerHTML = `<td><input type="text" value="${item.mon}"></td><td><input type="text" value="${item.gv}"></td><td><input type="text" value="${item.gc}"></td><td style="text-align:center"><button class="btn btn-danger" onclick="deleteRow(this)">X</button></td>`;
                    });
                }

                if(data.periodData) Object.assign(periodData, data.periodData);

                // Khôi phục KQHT
                if(data.kqht && data.kqht.length > 0) {
                    renderKqhtTable();
                    let kqhtTbody = document.getElementById("kqhtTbody");
                    for(let i=0; i<data.kqht.length; i++) {
                        let r = kqhtTbody.rows[i];
                        if(r) {
                            r.cells[2].querySelector('input').value = data.kqht[i].hl || "";
                            r.cells[3].querySelector('input').value = data.kqht[i].hk || "";
                            r.cells[4].querySelector('input').value = data.kqht[i].gc || "";
                        }
                    }
                }

                // Khôi phục Thu Chi
                if(data.thuChi && data.thuChi.length > 0) {
                    let tcTbody = document.getElementById("thuChiTbody");
                    tcTbody.innerHTML = "";
                    data.thuChi.forEach(tc => {
                        let r = document.createElement("tr");
                        r.innerHTML = `
                            <td><input type="text" value="${tc.ngay}" placeholder="dd/mm/yyyy"></td>
                            <td><input type="text" value="${tc.nd}"></td>
                            <td><input type="text" value="${tc.thu}" oninput="tinhTonQuy()"></td>
                            <td><input type="text" value="${tc.chi}" oninput="tinhTonQuy()"></td>
                            <td><input type="text" value="${tc.ton}" readonly style="background: #f0f0f0;"></td>
                            <td style="text-align:center"><button class="btn btn-danger" onclick="deleteRow(this); tinhTonQuy()">X</button></td>
                        `;
                        tcTbody.appendChild(r);
                    });
                }
            } catch(e) { console.log("Lỗi load data", e); }
        }

        // === CHUẨN BỊ DỮ LIỆU ĐỂ IN PDF TOÀN BỘ SỔ ===
        function prepareAndPrint() {
            saveData(); // Cập nhật mọi thay đổi cuối cùng trước khi in

            // Điền dữ liệu Text tĩnh
            document.getElementById("p-truong").innerText = document.getElementById("truong").value.toUpperCase();
            document.getElementById("p-lop").innerText = document.getElementById("tenLop").value;
            document.getElementById("p-nam").innerText = document.getElementById("namHoc").value;
            document.getElementById("p-gvcn").innerText = document.getElementById("gvcn").value;
            document.getElementById("p-noiquy").innerText = document.getElementById("noiQuy").value;

            // Bảng GVBM
            let gvTable = document.getElementById("tblGvbm");
            let pGvTable = document.getElementById("p-tblGvbm");
            pGvTable.innerHTML = "<tr><th>Môn học</th><th>Họ và tên Giáo viên</th><th>Ghi chú</th></tr>";
            for(let i=1; i<gvTable.rows.length; i++) {
                let r = gvTable.rows[i];
                let mon = r.cells[0].querySelector('input')?.value || r.cells[0].innerText;
                let gv = r.cells[1].querySelector('input').value;
                let gc = r.cells[2].querySelector('input').value;
                if(mon || gv) pGvTable.innerHTML += `<tr><td>${mon}</td><td>${gv}</td><td>${gc}</td></tr>`;
            }

            // Cán sự
            document.getElementById("p-lt").innerText = document.getElementById("lopTruong").value;
            document.getElementById("p-lpht").innerText = document.getElementById("lpht").value;
            document.getElementById("p-lpkl").innerText = document.getElementById("lpkl").value;
            document.getElementById("p-lpvtm").innerText = document.getElementById("lpvtm").value;
            document.getElementById("p-bt").innerText = document.getElementById("biThu").value;
            document.getElementById("p-ph").innerText = document.getElementById("phuhuynh").value;

            // Sơ đồ
            if(mapDataUrl) {
                document.getElementById("p-map").src = mapDataUrl;
                document.getElementById("p-map").style.display = "inline-block";
            }

            // Danh sách tổ
            let dsToHtml = "";
            ['Tổ 1', 'Tổ 2', 'Tổ 3', 'Tổ 4'].forEach(to => {
                let hsTo = students.filter(s => s.to === to);
                if(hsTo.length > 0) {
                    dsToHtml += `<p class="print-bold" style="margin-top:10px;">${to}</p><table class="print-table"><tr><th style="width:50px">STT</th><th>Họ và Tên</th></tr>`;
                    hsTo.forEach((hs, idx) => { dsToHtml += `<tr><td style="text-align:center">${idx+1}</td><td>${hs.name}</td></tr>`; });
                    dsToHtml += `</table>`;
                }
            });
            document.getElementById("p-dsTo").innerHTML = dsToHtml;

            // Kế hoạch GD
            document.getElementById("p-siso").innerText = document.getElementById("tsHS").value;
            document.getElementById("p-namnu").innerText = document.getElementById("namNu").value;
            document.getElementById("p-doan").innerText = document.getElementById("doanVien").value;
            document.getElementById("p-luuban").innerText = document.getElementById("luuBan").value;
            document.getElementById("p-thuanloi").innerText = document.getElementById("thuanLoi").value;
            document.getElementById("p-khokhan").innerText = document.getElementById("khoKhan").value;
            
            document.getElementById("p-hk1").innerText = document.getElementById("hkYeuCau").value;
            document.getElementById("p-hk2").innerText = document.getElementById("hkChiTieu").value;
            document.getElementById("p-hk3").innerText = document.getElementById("hkBienPhap").value;

            document.getElementById("p-hl1").innerText = document.getElementById("hlYeuCau").value;
            document.getElementById("p-hl2").innerText = document.getElementById("hlChiTieu").value;
            document.getElementById("p-hl3").innerText = document.getElementById("hlBienPhap").value;

            document.getElementById("p-hn1").innerText = document.getElementById("hnYeuCau").value;
            document.getElementById("p-hn2").innerText = document.getElementById("hnBienPhap").value;
            document.getElementById("p-chitieu").innerText = document.getElementById("chiTieuChung").value;

            // === TẠO CÁC TRANG ĐỘNG (Tháng, Sơ kết, KQHT, Thu chi) ===
            let dContainer = document.getElementById("p-dynamic-pages");
            dContainer.innerHTML = ""; // Clear old

            // 1. Kế hoạch các tháng & Sơ kết
            periodKeys.forEach(k => {
                let p = periodData[k];
                // Chỉ in những trang có dữ liệu nhập vào (check nd hoặc sơ kết có dữ liệu)
                let hasData = (p.nd && p.nd.trim() !== "") || (p.skHocLuc && p.skHocLuc.trim() !== "");
                // Có thể bỏ qua check này để in file khung trống nếu thích, ở đây cứ in tất cả ra.
                
                dContainer.innerHTML += `<div class="page-break"></div>`;
                if (k.includes("Sơ kết") || k.includes("Tổng kết")) {
                    dContainer.innerHTML += `
                        <div class="print-title">${k.toUpperCase()}</div>
                        <p class="print-bold">1. Đánh giá Học lực & Hạnh kiểm:</p>
                        <p style="white-space: pre-line;">${p.skHocLuc}</p>
                        <p class="print-bold" style="margin-top:15px;">2. Các phong trào (Ưu / Khuyết điểm):</p>
                        <p style="white-space: pre-line;">${p.skPhongTrao}</p>
                        <p class="print-bold" style="margin-top:15px;">3. Phương hướng sắp tới:</p>
                        <p style="white-space: pre-line;">${p.skPhuongHuong}</p>
                    `;
                } else {
                    dContainer.innerHTML += `
                        <div class="print-title">KẾ HOẠCH ${k.toUpperCase()}</div>
                        <p class="print-bold">1. Nội dung công tác trọng tâm:</p>
                        <p style="white-space: pre-line;">${p.nd}</p>
                        <p class="print-bold" style="margin-top: 20px;">2. Sơ kết hàng tuần:</p>
                        <table class="print-table">
                            <tr><th>Tiêu chí</th><th>Tuần 1</th><th>Tuần 2</th><th>Tuần 3</th><th>Tuần 4</th></tr>
                            <tr><td>Đi trễ / Vắng</td><td>${p.t1v}</td><td>${p.t2v}</td><td>${p.t3v}</td><td>${p.t4v}</td></tr>
                            <tr><td>Vi phạm nề nếp</td><td>${p.t1n}</td><td>${p.t2n}</td><td>${p.t3n}</td><td>${p.t4n}</td></tr>
                            <tr><td>Điểm Tốt / Xấu</td><td>${p.t1d}</td><td>${p.t2d}</td><td>${p.t3d}</td><td>${p.t4d}</td></tr>
                            <tr><td>Xếp loại Tuần</td><td>${p.t1x}</td><td>${p.t2x}</td><td>${p.t3x}</td><td>${p.t4x}</td></tr>
                        </table>
                    `;
                }
            });

            // 2. Trang Kết Quả Học Tập
            if(students.length > 0) {
                let kqhtHtml = `<div class="page-break"></div><div class="print-title">KẾT QUẢ HỌC TẬP & RÈN LUYỆN</div>`;
                kqhtHtml += `<table class="print-table"><tr><th style="width:50px">STT</th><th>Họ và Tên</th><th>Học lực</th><th>Hạnh kiểm</th><th>Ghi chú</th></tr>`;
                let kqhtTbody = document.getElementById("kqhtTbody");
                for(let i=0; i<kqhtTbody.rows.length; i++) {
                    let r = kqhtTbody.rows[i];
                    kqhtHtml += `<tr>
                        <td style="text-align:center">${i+1}</td>
                        <td>${students[i].name}</td>
                        <td style="text-align:center">${r.cells[2].querySelector('input').value}</td>
                        <td style="text-align:center">${r.cells[3].querySelector('input').value}</td>
                        <td>${r.cells[4].querySelector('input').value}</td>
                    </tr>`;
                }
                kqhtHtml += `</table>`;
                dContainer.innerHTML += kqhtHtml;
            }

            // 3. Trang Thu Chi (Quỹ Lớp)
            let tcTbody = document.getElementById("thuChiTbody");
            if(tcTbody.rows.length > 0 && tcTbody.rows[0].cells[1].querySelector('input').value.trim() !== "") {
                let tcHtml = `<div class="page-break"></div><div class="print-title">CÁC KHOẢN THU CHI (QUỸ LỚP)</div>`;
                tcHtml += `<table class="print-table"><tr><th>Ngày tháng</th><th>Nội dung</th><th>Thu</th><th>Chi</th><th>Tồn quỹ</th></tr>`;
                for(let i=0; i<tcTbody.rows.length; i++) {
                    let r = tcTbody.rows[i];
                    tcHtml += `<tr>
                        <td style="text-align:center">${r.cells[0].querySelector('input').value}</td>
                        <td>${r.cells[1].querySelector('input').value}</td>
                        <td style="text-align:right">${r.cells[2].querySelector('input').value}</td>
                        <td style="text-align:right">${r.cells[3].querySelector('input').value}</td>
                        <td style="text-align:right; font-weight:bold">${r.cells[4].querySelector('input').value}</td>
                    </tr>`;
                }
                tcHtml += `</table>`;
                dContainer.innerHTML += tcHtml;
            }

            // Gọi lệnh in (Trình duyệt sẽ tự lo việc kết xuất PDF)
            window.print();
        }
    </script>
</body>
</html>