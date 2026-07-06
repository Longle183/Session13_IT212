# History Prompts - TechNova Smart E-Shop

## Prompt 1
Đóng vai Senior Business Analyst. Dựa trên yêu cầu thô của khách hàng TechNova, hãy bóc tách hệ thống Smart E-Shop thành Actors, nghiệp vụ chính, vấn đề hiện tại và mục tiêu số hóa.

## Prompt 2
Từ yêu cầu thô, hãy phân loại thành Functional Requirements và Non-functional Requirements. Đánh mã FR/NFR rõ ràng, tránh bỏ sót yêu cầu bảo mật và hiệu năng.

## Prompt 3
Hãy xác định các Actor của hệ thống gồm Guest, Customer, Staff, Manager và System. Mô tả quyền hạn, mục tiêu sử dụng và giới hạn truy cập của từng Actor.

## Prompt 4
Viết User Stories cho từng Actor theo mẫu: Là một [Actor], tôi muốn [chức năng], để [lợi ích]. Bảo đảm có đủ khách hàng, nhân viên kho và quản lý.

## Prompt 5
Tạo Use Case tổng quan bằng Mermaid cho Smart E-Shop. Sơ đồ phải thể hiện xem sản phẩm, đăng ký, đăng nhập, quản lý sản phẩm, quản lý người dùng, xem doanh thu và đặt hàng.

## Prompt 6
Use Case đang thiếu phân quyền giữa Staff và Manager. Hãy chỉnh lại để Staff chỉ quản lý sản phẩm, Manager quản lý người dùng và xem thống kê.

## Prompt 7
Thiết kế ERD Mermaid với Users, Roles, User_Roles, Products, Categories, Orders, Order_Items. Bổ sung Cart, Cart_Items, Refresh_Tokens và Audit_Logs nếu phù hợp.

## Prompt 8
ERD cần xử lý quan hệ N-N giữa Users và Roles. Hãy thêm bảng trung gian user_roles và giải thích lý do chuẩn hóa.

## Prompt 9
Dựa trên ERD, hãy đề xuất kiểu dữ liệu chính cho từng bảng và nêu khóa chính, khóa ngoại, unique constraint, index cần có.

## Prompt 10
Viết tài liệu SRS theo chuẩn IEEE gồm Introduction, Scope, Overall Description, Specific Requirements, External Interface, NFR và Appendix.

## Prompt 11
Rà soát SRS để bảo đảm yêu cầu thô của TechNova không bị bỏ sót: khách xem sản phẩm, giỏ hàng, thanh toán, đăng nhập, admin, phân quyền, bảo mật, hiệu năng.

## Prompt 12
Đóng vai Solution Architect. Đề xuất kiến trúc backend API Spring Boot theo mô hình Layered Architecture gồm Controller, Service, Repository, Entity, DTO, Security, Exception.

## Prompt 13
Tạo sơ đồ Architecture bằng Mermaid/flowchart cho Browser -> REST API -> Security/JWT -> Service -> Repository -> MySQL.

## Prompt 14
Đóng vai Senior Java Developer. Sinh cấu trúc package Maven Spring Boot cho smart-eshop với Java 21, Spring Boot 3, Spring Security 6, JPA, MySQL, Validation và JWT.

## Prompt 15
Sinh class Entity JPA cho User, Role, Product, Category, Cart, CartItem, Order, OrderItem, RefreshToken, AuditLog. Dùng FetchType.LAZY cho quan hệ để tránh N+1.

## Prompt 16
Kiểm tra Entity có nguy cơ N+1 Query ở User-Roles và Order-Items. Đề xuất @EntityGraph trong Repository để fetch đúng lúc.

## Prompt 17
Sinh Repository cho UserRepository, ProductRepository, OrderRepository. Bắt buộc có @EntityGraph cho findByUsernameWithRoles và findByIdWithItems.

## Prompt 18
Sinh DTO cho AuthRequest, RegisterRequest, ProductRequest, ProductResponse, CartItemRequest, OrderResponse, ApiErrorResponse. Có validation annotation.

## Prompt 19
Sinh Mapper đơn giản để convert Entity sang DTO, không để Controller trả trực tiếp Entity.

## Prompt 20
Sinh JwtService để tạo và validate JWT, có expiration time cấu hình từ application.properties.

## Prompt 21
Sinh JwtAuthenticationFilter cho Spring Security 6. Đọc Authorization Bearer token, set SecurityContext nếu token hợp lệ.

## Prompt 22
Cấu hình SecurityFilterChain. /api/v1/public/** permitAll, /api/v1/admin/products/** cần STAFF hoặc MANAGER, /api/v1/admin/users/** cần MANAGER.

## Prompt 23
Sinh CustomAuthenticationEntryPoint để lỗi 401 trả JSON, không trả HTML mặc định.

## Prompt 24
Sinh CustomAccessDeniedHandler để lỗi 403 trả JSON, có status, error, message, path, timestamp.

## Prompt 25
Sinh AuthController với register và login. Password phải BCrypt, login trả JWT token.

## Prompt 26
Sinh PublicProductController để Guest/Customer xem danh sách và chi tiết sản phẩm.

## Prompt 27
Sinh AdminProductController để STAFF/MANAGER thêm, sửa, xóa sản phẩm. ProductRequest phải validate tên không trống và giá > 0.

## Prompt 28
Sinh ManagerUserController để MANAGER xem user và gán role cho nhân viên.

## Prompt 29
Sinh CartController và CartService để Customer thêm sản phẩm vào giỏ, cập nhật số lượng và xem giỏ hàng.

## Prompt 30
Sinh OrderController và OrderService để Customer tạo đơn hàng từ giỏ hàng. Kiểm tra tồn kho trước khi đặt.

## Prompt 31
Sinh GlobalExceptionHandler xử lý MethodArgumentNotValidException, ResourceNotFoundException, BadRequestException và trả JSON thống nhất.

## Prompt 32
Sinh dữ liệu seed bằng CommandLineRunner: roles ROLE_CUSTOMER, ROLE_STAFF, ROLE_MANAGER; tài khoản manager, staff; vài sản phẩm mẫu.

## Prompt 33
Rà soát Controller: không chứa business logic, chỉ nhận request, gọi service, trả response.

## Prompt 34
Rà soát Service: transaction đúng chỗ, @Transactional cho create order, readOnly cho query.

## Prompt 35
Rà soát bảo mật: không hardcode secret trong code Java, secret lấy từ application.properties.

## Prompt 36
Rà soát N+1 lần cuối: User.roles LAZY, Order.items LAZY, Product.category LAZY và Repository dùng EntityGraph cho endpoint cần dữ liệu liên quan.

## Prompt 37
Viết README hướng dẫn chạy: tạo database MySQL, sửa username/password, mvn spring-boot:run, test API bằng Postman.

## Prompt 38
Viết danh sách API endpoint kèm quyền truy cập: Public, Customer, Staff, Manager.

## Prompt 39
Viết phần giải thích vì sao dùng DTO thay vì trả Entity trực tiếp.

## Prompt 40
Viết phần giải thích vì sao dùng JWT và RBAC phù hợp yêu cầu khách hàng.

## Prompt 41
Viết phần giải thích giải pháp hiệu năng cho hàng chục ngàn truy cập: indexing, pagination, stateless API, connection pool, lazy loading, entity graph.

## Prompt 42
Chuẩn hóa lại tài liệu, loại bỏ câu văn AI như 'Here is your document', dùng văn phong học thuật nhưng dễ hiểu cho sinh viên.

## Prompt 43
Tổng hợp toàn bộ prompts thành History_Prompts.md, chỉ ghi prompt, không ghi câu trả lời AI, để đúng yêu cầu nộp bài.

## Additional AI-Assisted Coding Prompts for Runnable Backend

Prompt 41: Đóng vai Senior Spring Boot Developer. Dựa trên SRS TechNova, hãy thiết kế package structure theo Layered Architecture: controller, service, repository, entity, dto, mapper, security, exception, config.

Prompt 42: Hãy sinh pom.xml cho Spring Boot 3, Java 21, Spring Web, Spring Data JPA, Spring Security, Validation, MySQL, Lombok, JWT jjwt và springdoc-openapi.

Prompt 43: Hãy sinh các JPA Entity cho Users, Roles, Products, Categories, Carts, CartItems, Orders, OrderItems, RefreshTokens. Bắt buộc dùng FetchType.LAZY cho quan hệ để tránh N+1.

Prompt 44: Hãy rà soát entity User và Role. Vì User có nhiều Role và Role có nhiều User, hãy thiết kế quan hệ Many-to-Many qua bảng user_roles.

Prompt 45: Hãy sinh Repository cho User, Product, Cart và Order. Bắt buộc dùng @EntityGraph ở các query cần lấy roles, cart items, product, order items để xử lý N+1.

Prompt 46: Hãy sinh DTO request/response cho Auth, Product, User, Cart và Order. Không trả trực tiếp Entity ra Controller.

Prompt 47: Hãy sinh Spring Security 6 configuration với JWT stateless, permitAll cho /api/v1/auth/** và /api/v1/public/**.

Prompt 48: Hãy cấu hình phân quyền: /api/v1/admin/products/** chỉ STAFF hoặc MANAGER được truy cập; /api/v1/admin/users/** chỉ MANAGER được truy cập.

Prompt 49: Hãy sinh JwtService để tạo token, đọc username/email từ token và validate token.

Prompt 50: Hãy sinh JwtAuthenticationFilter dùng OncePerRequestFilter và đặt authentication vào SecurityContext nếu token hợp lệ.

Prompt 51: Hãy sinh AuthenticationEntryPoint tùy chỉnh để lỗi 401 trả về JSON thay vì trang lỗi mặc định.

Prompt 52: Hãy sinh AccessDeniedHandler tùy chỉnh để lỗi 403 trả về JSON thay vì trang lỗi mặc định.

Prompt 53: Hãy sinh GlobalExceptionHandler xử lý ResourceNotFoundException, BadRequestException, ValidationException và lỗi hệ thống.

Prompt 54: Hãy sinh ProductService và ProductController theo Clean Code. Controller chỉ nhận request và gọi service, không chứa logic nghiệp vụ.

Prompt 55: Hãy sinh UserAdminService để Manager xem danh sách user và gán quyền cho nhân viên.

Prompt 56: Hãy sinh CartService cho khách hàng thêm sản phẩm vào giỏ, xem giỏ và xóa giỏ.

Prompt 57: Hãy sinh OrderService cho luồng checkout từ Cart sang Order, kiểm tra tồn kho và cập nhật số lượng sản phẩm.

Prompt 58: Hãy bổ sung Bean Validation: tên sản phẩm không được trống, giá > 0, số lượng >= 0, email hợp lệ, password ít nhất 6 ký tự.

Prompt 59: Hãy tạo DataInitializer để seed role CUSTOMER, STAFF, MANAGER và tài khoản demo manager/staff.

Prompt 60: Hãy tạo README hướng dẫn chạy project, cấu hình MySQL, test JWT và mô tả cách xử lý N+1 Query.
