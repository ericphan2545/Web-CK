# Food Library & BMI Checker

Ứng dụng web thư viện món ăn và kiểm tra chỉ số BMI.

## 📁 Cấu Trúc Thư Mục

```
food-library/
│
├── index.html              # Trang chủ - Thư viện món ăn
├── ibmchecker.html         # Trang kiểm tra BMI
│
├── css/
│   ├── base.css            # Reset, fonts, CSS variables
│   ├── layout.css          # Layout tổng thể (header, footer, grid)
│   ├── components.css      # Components (cards, buttons, forms...)
│   └── theme.css           # Quản lý Dark/Light mode
│
├── js/
│   ├── theme.js            # Quản lý Dark/Light mode (dùng chung)
│   ├── food-library.js     # Logic cho trang thư viện món ăn
│   └── bmi-checker.js      # Logic cho trang kiểm tra BMI
│
├── assets/
│   ├── images/             # Hình ảnh món ăn
│   │   ├── pho.jpg
│   │   └── banhmi.jpg
│   └── icons/              # Icons (nếu cần)
│
└── README.md
```

## 🎨 CSS Architecture

### base.css
- CSS Reset
- Import Google Fonts (Playfair Display, Quicksand)
- CSS Variables (màu sắc, spacing, typography)
- Animations cơ bản

### layout.css
- Layout tổng thể (header, main, footer)
- Grid system (grid-2, grid-3, grid-4)
- Flexbox utilities
- Responsive breakpoints

### components.css
- Logo
- Navigation
- Buttons (primary, secondary)
- Cards (food-card)
- Search bar & filters
- Form elements
- BMI result components
- Nutrition cards

### theme.css
- Light theme (mặc định)
- Dark theme
- Theme toggle button
- System preference detection

## 📜 JavaScript Architecture

### theme.js
- `ThemeManager` object quản lý theme
- Load/save theme từ localStorage
- Toggle giữa dark/light mode
- Được sử dụng chung cho tất cả các trang

### food-library.js
- `FoodLibrary` object quản lý trang thư viện
- Tìm kiếm món ăn (với debounce)
- Lọc theo danh mục
- Toggle yêu thích

### bmi-checker.js
- `BMIChecker` object quản lý trang BMI
- Multi-step form navigation
- Tính toán BMI và dinh dưỡng
- Gợi ý món ăn theo BMI

## 🌓 Dark/Light Mode

Ứng dụng hỗ trợ chuyển đổi giữa Dark và Light mode:
- Click vào nút 🌙/☀️ ở góc phải dưới màn hình
- Theme được lưu vào localStorage
- Tự động detect system preference

## 🚀 Tính Năng

### Food Library (index.html)
- Hiển thị danh sách món ăn dạng grid
- Tìm kiếm món ăn theo tên
- Lọc theo danh mục (Món Việt, Món Á, Món Âu...)
- Lọc theo độ khó và thời gian nấu
- Thêm món ăn yêu thích

### BMI Checker (ibmchecker.html)
- Nhập thông tin: giới tính, chiều cao, cân nặng
- Tính toán chỉ số BMI
- Hiển thị kết quả với thang đo trực quan
- Lời khuyên dinh dưỡng
- Gợi ý lượng calo và macro cần nạp
- Gợi ý món ăn phù hợp

## 🎯 CSS Variables

```css
:root {
    /* Primary Colors */
    --primary-green: #2E7D32;
    --light-green: #4CAF50;
    --mint-green: #81C784;
    --pale-green: #C8E6C9;
    --soft-green: #E8F5E9;
    
    /* Neutral */
    --white: #FFFFFF;
    --off-white: #FAFFFE;
    --dark-text: #1B5E20;
    --gray-text: #5D7A5F;
    
    /* Spacing */
    --spacing-xs: 0.25rem;
    --spacing-sm: 0.5rem;
    --spacing-md: 1rem;
    --spacing-lg: 1.5rem;
    --spacing-xl: 2rem;
    
    /* Border Radius */
    --radius-sm: 8px;
    --radius-md: 12px;
    --radius-lg: 16px;
    --radius-xl: 20px;
    --radius-full: 50px;
}
```

## 📱 Responsive Design

- Desktop: 4 columns grid
- Tablet (< 1200px): 3 columns
- Tablet (< 900px): 2 columns
- Mobile (< 600px): 1 column

## 🛠️ Cách Sử Dụng

1. Mở `index.html` trong trình duyệt để xem thư viện món ăn
2. Mở `ibmchecker.html` để kiểm tra chỉ số BMI
3. Click nút theme toggle để chuyển đổi Dark/Light mode

## 📝 License

© 2025 FoodLibrary. All rights reserved.

