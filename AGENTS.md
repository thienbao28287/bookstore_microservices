# Frontend Project Rules & Knowledge Scope (`AGENTS.md`)

## 1. Tech Stack & Ecosystem

- **Build Tool & Core:** Vite + React + TypeScript (`.ts` / `.tsx`, ES6+).
- **Routing:** `react-router-dom`.
- **State Management:**
  - _Local UI State:_ `useState`, `useReducer`.
  - _Shared / Global State:_ `useContext` + `useReducer` (cho phạm vi vừa/nhỏ) hoặc `@reduxjs/toolkit` + `react-redux` (cho global state phức tạp toàn app).
- **HTTP Client:** `axios` (Service Layer + Instance + Interceptors).
- **Form & Validation:** `react-hook-form` + `zod` + `@hookform/resolvers` (hoặc Controlled Form chuẩn cho form đơn giản).
- **Styling:** CSS thuần với CSS Variables (`styles/variables.css`, `styles/global.css`) hoặc Tailwind CSS.

---

## 2. Cấu trúc thư mục & Trách nhiệm (Architecture Rules)

Tuân thủ nghiêm ngặt kiến trúc **Feature-based** ở thư mục gốc của dự án:

- `app/`: Chỉ chứa cấu hình cấp toàn ứng dụng (`store.ts`, `providers.tsx` bọc Redux `Provider`, `BrowserRouter`, Context Providers).
- `assets/`: Tài nguyên tĩnh import qua Vite bundler (`images/`, `icons/`, `fonts/`). **Cấm** đặt logic code tại đây. (File tĩnh truy cập trực tiếp qua URL đặt ở `public/`).
- `components/`:
  - `ui/`: Component giao diện tái sử dụng toàn app (`Button.tsx`, `Input.tsx`, `Modal.tsx`, `Loading.tsx`, `EmptyState.tsx`). **Cấm** gọi API, **cấm** kết nối Redux/Global store; chỉ nhận dữ liệu qua `props`.
  - `layout/`: Khung bố cục (`Header.tsx`, `Sidebar.tsx`, `Footer.tsx`, `MainLayout.tsx`).
- `constants/`: Chứa hằng số cố định dùng nhiều nơi (`routes.ts`, `storageKeys.ts`, `appConfig.ts`). **Cấm** hardcode route path hoặc storage key rải rác trong component.
- `features/<feature-name>/`: Gom nhóm code theo từng nghiệp vụ (`auth/`, `products/`, `cart/`). Bên trong gồm:
  - `components/`: UI chỉ phục vụ riêng feature đó (ví dụ: `ProductCard.tsx`).
  - `services/`: Hàm gọi API riêng của feature (ví dụ: `productService.ts`).
  - `types/`: Kiểu dữ liệu riêng của feature (nếu cần).
  - `<feature>Slice.ts` & `<feature>Selectors.ts`: Quản lý state Redux của feature.
- `hooks/`: Custom hooks tái sử dụng nhiều nơi (`useDebounce.ts`, `useToggle.ts`, `useLocalStorage.ts`). Bắt buộc bắt đầu bằng `use`, chỉ đóng gói logic, **không** render UI.
- `pages/`: Component đại diện cho từng route (`HomePage.tsx`, `ProductsPage.tsx`). Chỉ đóng vai trò lắp ráp layout, gọi feature component và điều phối dữ liệu cấp màn hình; **không** viết UI chi tiết quá dài tại đây.
- `routes/`: Tập trung cấu hình route tại `AppRoutes.tsx` sử dụng hằng số từ `constants/routes.ts`, hỗ trợ dynamic params (`useParams`), query params (`useSearchParams`) và điều hướng (`useNavigate`).
- `services/`: Cấu hình `apiClient.ts` (Axios instance + interceptors) và `endpoints.ts`.
- `styles/`: Style toàn cục (`global.css`, `variables.css`).
- `types/`: Chứa các `interface` và `type` dùng chung toàn dự án.
- `utils/`: Hàm tiện ích thuần túy (`formatCurrency.ts`, `formatDate.ts`). **Cấm** phụ thuộc React hoặc gọi hooks bên trong `utils/`.

---

## 3. Quy chuẩn HTML & CSS

### 3.1. HTML & Accessibility

- **HTML Semantic:** Sử dụng đúng thẻ ngữ nghĩa (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<form>`, `<label>`...); tránh lạm dụng `<div>` hoặc dùng thẻ sai chức năng.
- **Accessibility (A11y):** Gắn thuộc tính `alt` mô tả rõ ràng cho `<img>`, liên kết `<label htmlFor="...">` với `<input>` tương ứng.

### 3.2. CSS Core & Layout

- Dùng tailwind css
- **Box Model & Đơn vị:** Luôn thiết lập `box-sizing: border-box;`. Dùng linh hoạt `px`, `%`, `rem` (theo cỡ chữ gốc `<html>`), `vw`/`vh`.
- **Selectors & Specificity:** Nắm vững thứ tự ưu tiên (`!important` > Inline > ID > Class > Tag); hạn chế tối đa `!important`. Tận dụng pseudo-classes (`:hover`, `:focus`, `:nth-child()`) và pseudo-elements (`::before`, `::after`).
- **Layout & Position:**
  - Phân biệt rõ `block`, `inline`, `inline-block`.
  - Dùng **Flexbox** cho bố cục 1 chiều (`justify-content`, `align-items`, `gap`) và **CSS Grid** cho lưới 2 chiều.
  - Dùng `position` (`relative`, `absolute`, `fixed`, `sticky`) đúng ngữ cảnh.
- **Responsive Design:** Dùng `@media` queries cho các breakpoints; đặt `max-width: 100%` cho ảnh để chống tràn; dùng `clamp()` cho cỡ chữ co giãn linh hoạt.
- **Biến CSS & Chuyển động:** Khai báo màu sắc/kích thước dùng chung trong `:root` (`variables.css`) để dễ bảo trì và làm Dark Mode. Dùng `transition` cho hiệu ứng tương tác và `@keyframes` + `animation` cho chuyển động phức tạp.

---

## 4. Quy chuẩn JavaScript (ES6+)

- **Khai báo & Hàm:** Chỉ dùng `const` và `let` (cấm `var`). Ưu tiên **Arrow Function** (`() => {}`).
- **Cú pháp hiện đại:** Áp dụng Destructuring, Spread/Rest (`...`), Template Literals, Optional Chaining (`?.`), Nullish Coalescing (`??`).
- **Thao tác dữ liệu chuẩn:**
  - _Object:_ `Object.keys()`, `Object.values()`, `Object.entries()`, `Object.fromEntries()`, `Object.hasOwn()`.
  - _String:_ `trim()`, `split()`, `toUpperCase()`, `toLowerCase()`, `includes()`.
  - _Array:_ `push()`, `join()`, `slice()`, `splice()`, `flat()`, `forEach()`, `map()`, `filter()`, `find()`, `findIndex()`, `some()`, `every()`, `reduce()`, `sort()`, `includes()`.
- **Storage, JSON & URL:**
  - Thao tác `localStorage` / `sessionStorage` luôn đi kèm `JSON.stringify()` và `JSON.parse()` (bọc `JSON.parse` trong `try/catch`).
  - Xử lý query string trên URL bằng `URLSearchParams`.
- **Bất đồng bộ:** Dùng `Promise`, `async/await` kết hợp `try/catch` để bắt lỗi đầy đủ.

---

## 5. Quy chuẩn ReactJS & Service Layer

### 5.1. Hooks, Render & Form

- **Hooks & Tối ưu:** Sử dụng đúng mục đích `useState`, `useEffect`, `useRef`, `useReducer`, `useContext`, `useCallback`, `useMemo`, `React.memo` và tách **Custom Hooks** khi logic lặp lại.
- **Render List & Điều kiện:** Luôn truyền `key` duy nhất (như `item.id`) khi `.map()`, tránh dùng `index` nếu danh sách có thêm/xóa/sắp xếp. Tránh lỗi render số `0` khi dùng toán tử `&&`.
- **Form & Validation:** Dùng `react-hook-form` + `zod` (`zodResolver`) cho các form nghiệp vụ. Với form đơn giản, dùng Controlled Components (`value` + `onChange`) và luôn gọi `e.preventDefault()` khi submit.

### 5.2. Gọi API & Trạng thái UI

- **Không hardcode URL:** `baseURL` bắt buộc đọc từ `import.meta.env.VITE_API_BASE_URL`.
- **Tập trung Endpoint:** Khai báo toàn bộ đường dẫn API trong `services/endpoints.ts`.
- **Không gọi API trong UI:** Component tuyệt đối không gọi trực tiếp `axios.get(...)` hay `fetch("https://...")`. Mọi request phải đi qua `apiClient` trong `services/` hoặc `features/<name>/services/`.
- **Interceptors:** Cấu hình tự động gắn token ở request interceptor; bóc tách `response.data` và xử lý lỗi tập trung ở response interceptor.
- **3 trạng thái UI bắt buộc:** Mọi màn hình/component tải dữ liệu từ API đều phải xử lý đủ 3 trạng thái: `isLoading`, `error` và `data`.

---

## 6. Quy chuẩn TypeScript & Tích hợp React

- **Strict Type Safety:**
  - Bật `"strict": true` trong `tsconfig.json`.
  - **Cấm dùng `any`:** Dùng `unknown` khi chưa rõ kiểu dữ liệu (như response lỗi hoặc `JSON.parse`) và thực hiện Type Narrowing (`typeof`, `instanceof`, `in`, `?.`) trước khi dùng.
  - Tận dụng **Type Inference** cho biến khởi tạo đơn giản; khai báo kiểu tường minh cho tham số hàm và giá trị trả về.
- **`interface` vs `type`:**
  - Dùng `interface` cho cấu trúc Object, API Model và Component Props.
  - Dùng `type` cho Union (`"idle" | "loading" | "error"`), Intersection (`&`), Tuple và Utility Types.
- **Gõ kiểu đặc thù trong React (`.tsx`):**
  - _Props & Children:_ Định nghĩa `interface ComponentNameProps` rõ ràng; dùng `React.ReactNode` cho prop `children`.
  - _Hooks:_ Truyền Generic khi giá trị khởi tạo là `null` hoặc mảng rỗng (`useState<User | null>(null)`, `useRef<HTMLInputElement>(null)`).
  - _Events:_ Khai báo đúng kiểu sự kiện như `React.ChangeEvent<HTMLInputElement>` hoặc `React.FormEvent<HTMLFormElement>`.
- **Import & Async:** Dùng `import type` khi chỉ import kiểu dữ liệu; định nghĩa kiểu trả về `Promise<T>` cho hàm `async`.

---

## 7. Quy chuẩn đặt tên & Bảo mật (Naming & Git)

- **Quy tắc đặt tên:**
  - `PascalCase`: File Component (`.tsx`), tên Component, `interface`, `type` (ví dụ: `ProductCard.tsx`, `HomePage.tsx`, `interface UserProfile`).
  - `camelCase` với tiền tố `use`: Custom hooks (ví dụ: `useDebounce.ts`, `useLocalStorage.ts`).
  - `camelCase`: Biến, hàm, file service, utils, constants, slices (ví dụ: `apiClient.ts`, `formatCurrency.ts`, `productSlice.ts`).
  - `UPPER_SNAKE_CASE`: Hằng số cấu hình cố định (ví dụ: `ROUTES`, `ENDPOINTS`, `API_BASE_URL`).
  - `--kebab-case`: Biến CSS (ví dụ: `--color-primary`, `--radius-md`).
- **Bảo mật & Biến môi trường:**
  - Mọi biến môi trường ở frontend **bắt buộc** bắt đầu bằng `VITE_` (ví dụ: `VITE_API_BASE_URL`).
  - **Tuyệt đối không** đưa secret key / private key vào code frontend.
  - **Tuyệt đối không** commit file `.env` lên Git. Mọi biến mới phải được khai báo key rỗng vào `.env.example`.
  - File `.gitignore` bắt buộc chặn: `node_modules`, `dist`, `.env`, `.env.local`, `.env.*.local` và các file log.

---

## 8. Quy tắc khởi tạo cấu trúc thư mục (Scaffolding)

- Khi được yêu cầu **"dựng folder"** hoặc **"tạo cấu trúc thư mục"** theo chuẩn trên:
  - Tạo đầy đủ các thư mục ở thư mục gốc của dự án như đã quy định ở Mục 2.
  - Chỉ đặt file rỗng `.gitkeep` vào **các thư mục chưa có file nào bên trong** (ví dụ: `assets/images/`, `hooks/`, `utils/`...) để Git có thể track được thư mục rỗng.
  - **Không** tạo `.gitkeep` ở các thư mục đã có sẵn file khởi tạo (như `app/store.ts`, `services/apiClient.ts`, `routes/AppRoutes.tsx`...).
  - Khi thêm file code thực tế đầu tiên vào một thư mục sau này, hãy xóa file `.gitkeep` của thư mục đó đi cho gọn.
