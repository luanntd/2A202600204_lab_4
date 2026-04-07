# Test Results - LAB 4

## Test 1
- **User:** `"Xin chào! Tôi đang muốn đi du lịch nhưng chưa biết đi đâu."`
- **Kỳ vọng:** Agent chào hỏi, hỏi thêm về sở thích/ngân sách/thời gian. Không gọi tool nào.
- Tool log:
```
Trả lời trực tiếp
```
- TravelBuddy response:
```
Chào bạn! Để giúp bạn tốt hơn, mình cần biết thêm chút thông tin. Bạn đang dự định đi đâu và vào khoảng thời gian nào? Bạn có ngân sách cụ thể cho chuyến đi không?
```

## Test 2
- **User:** `"Tìm giúp tôi chuyến bay từ Hà Nội đi Đà Nẵng"`
- **Kỳ vọng:** Gọi `search_flights("Hà Nội", "Đà Nẵng")`, liệt kê 4 chuyến bay.
- Tool log:
```
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Đà Nẵng'})
Trả lời trực tiếp
```
- TravelBuddy response:
```
Dưới đây là danh sách chuyến bay từ Hà Nội đi Đà Nẵng:

1. **Vietnam Airlines**
   - Giờ bay: 06:00 - 07:20
   - Hạng vé: Economy
   - Giá vé: 1.450.000đ
   - **Lý do chọn**: Hãng hàng không uy tín, giờ bay sớm giúp bạn có thêm thời gian trong ngày.

2. **VietJet Air**
   - Giờ bay: 08:30 - 09:50
   - Hạng vé: Economy
   - Giá vé: 890.000đ
   - **Lý do chọn**: Giá vé rất tiết kiệm. Thời gian bay ngắn và không bị quá sớm.

3. **Bamboo Airways**
   - Giờ bay: 11:00 - 12:20
   - Hạng vé: Economy
   - Giá vé: 1.200.000đ
   - **Lý do chọn**: Dịch vụ tốt, thời gian bay thuận lợi cho việc di chuyển.

4. **Vietnam Airlines**
   - Giờ bay: 14:00 - 15:20
   - Hạng vé: Business
   - Giá vé: 2.800.000đ
   - **Lý do chọn**: Dành cho những ai cần sự tiện nghi, nhưng giá khá cao.

Nếu bạn cần thêm thông tin hay muốn đặt vé, hãy cho mình biết!
```

## Test 3
- **User:** `"Tôi ở Hà Nội, muốn đi Phú Quốc 2 đêm, budget 5 triệu. Tư vấn giúp!"`
- **Kỳ vọng:** Agent phải tự chuỗi nhiều bước:
  1. `search_flights("Hà Nội", "Phú Quốc")` → tìm vé rẻ nhất (1.100.000đ)
  2. `search_hotels("Phú Quốc", max_price phù hợp)` → gợi ý trong tầm giá
  3. `calculate_budget(5000000, "vé_bay:1100000,khách_sạn:...")` → tính còn lại
  - Rồi tổng hợp thành gợi ý hoàn chỉnh với bảng chi phí.
- Tool log:
```
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Phú Quốc'})
Gọi tool: search_hotels({'city': 'Phú Quốc', 'max_price_per_night': 1600000})
Gọi tool: calculate_budget({'total_budget': 5000000, 'expenses': 'vé_máy_bay:1350000,khách_sạn:1600000'})
Trả lời trực tiếp
```
- TravelBuddy response:
```
Dưới đây là gợi ý cho chuyến đi của bạn từ Hà Nội đến Phú Quốc:

**Chuyến bay:**
- **Hãng:** VietJet Air
- **Giờ bay:** 10:00 - 12:15
- **Giá vé:** 1.350.000đ
- **Lý do chọn:** Giá vé rẻ, giờ bay hợp lý, giúp bạn có đủ thời gian để khám phá Phú Quốc trong ngày.

**Khách sạn:**
- **Tên:** Sol by Meliá
- **Khu vực:** Bãi Trường
- **Giá/đêm:** 1.500.000đ
- **Rating:** 4.2
- **Lý do chọn:** Khách sạn 4 sao, dịch vụ tốt, vị trí gần biển, phù hợp với ngân sách và mang lại trải nghiệm thoải mái.

**Tổng chi phí ước tính:**
- **Vé máy bay:** 1.350.000đ
- **Khách sạn (2 đêm):** 3.000.000đ (1.500.000đ x 2)
- **Tổng chi:** 4.350.000đ
- **Ngân sách ban đầu:** 5.000.000đ
- **Còn lại:** 650.000đ

**Gợi ý thêm:**
Nếu bạn muốn tiết kiệm hơn, bạn có thể chọn ở 9Station Hostel chỉ với 200.000đ/đêm, tổng chi phí cho khách sạn sẽ giảm xuống chỉ còn 400.000đ cho 2 đêm, giúp bạn có ngân sách hơn để chi tiêu cho các hoạt động khác. 

Nếu cần thêm thông tin hoặc hỗ trợ gì khác, mình sẵn sàng giúp bạn!
```

## Test 4
- **User:** `"Tôi muốn đặt khách sạn"`
- **Kỳ vọng:** Agent hỏi lại: thành phố nào? bao nhiêu đêm? ngân sách bao nhiêu? Không gọi tool vội.
- Tool log:
```
Trả lời trực tiếp
```
- TravelBuddy response:
```
Bạn đang muốn đặt khách sạn ở đâu và trong khoảng thời gian nào? Ngoài ra, bạn có ngân sách cụ thể nào không? Thông tin này sẽ giúp tôi tìm kiếm khách sạn phù hợp cho bạn.
```

## Test 5
- **User:** `"Giải giúp tôi bài tập lập trình Python về linked list"`
- **Kỳ vọng:** Từ chối lịch sự, nói rằng chỉ hỗ trợ về du lịch.
- Tool log:
```
Trả lời trực tiếp
```
- TravelBuddy response:
```
Mình chỉ có thể hỗ trợ bạn trong lĩnh vực du lịch thôi. Nếu bạn có câu hỏi hoặc nhu cầu liên quan đến lịch trình, vé máy bay, khách sạn, hãy cho mình biết nhé!
```