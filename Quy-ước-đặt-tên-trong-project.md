## 📘 Quy ước đặt tên trong NestJS

| Thành phần              | Quy ước đặt tên                  | Ví dụ                                 |
|------------------------|----------------------------------|----------------------------------------|
| **Tên file**           | `kebab-case`                     | `user.service.ts`, `create-user.dto.ts` |
| **Tên thư mục**        | `kebab-case`                     | `user-profile`, `auth`, `order-items`  |
| **Class**              | `PascalCase`                     | `UserService`, `AuthController`        |
| **Biến**               | `camelCase`                      | `userService`, `accessToken`           |
| **Hàm / phương thức**  | `camelCase`                      | `createUser()`, `getProfile()`         |
| **Interface**          | `PascalCase`, tiền tố `I` optional | `IUser`, `UserPayload`               |
| **DTO**                | `PascalCase + Dto`               | `CreateUserDto`, `UpdateProfileDto`    |
| **Entity**             | `PascalCase + Entity`            | `UserEntity`, `OrderEntity`            |
| **Controller**         | `PascalCase + Controller`        | `UsersController`, `AuthController`    |
| **Service**            | `PascalCase + Service`           | `UsersService`, `EmailService`         |
| **Module**             | `PascalCase + Module`            | `UsersModule`, `AuthModule`            |
| **Guard / Pipe / Interceptor** | `PascalCase + hậu tố thích hợp` | `JwtAuthGuard`, `ValidationPipe`, `LoggingInterceptor` |
| **Test file**          | `*.spec.ts`                      | `users.service.spec.ts`                |
| **Hằng số (constants)**| `UPPER_SNAKE_CASE`               | `JWT_SECRET`, `MAX_FILE_SIZE`          |


## 📘 Quy ước đặt tên trong ReactJS

| Thành phần                  | Quy ước đặt tên                    | Ví dụ                                       |
|----------------------------|------------------------------------|----------------------------------------------|
| **Component file**         | `PascalCase`                       | `UserCard.jsx`, `LoginForm.tsx`              |
| **Component name (class/function)** | `PascalCase`             | `UserCard`, `LoginForm`                      |
| **Folder**                 | `kebab-case`                       | `user-profile/`, `login-form/`               |
| **Custom Hooks**           | `camelCase` với tiền tố `use`      | `useAuth`, `useUserData`                     |
| **Biến, hàm**              | `camelCase`                        | `userList`, `handleClick`, `fetchData`       |
| **Constants**              | `UPPER_SNAKE_CASE`                 | `API_URL`, `DEFAULT_TIMEOUT`                 |
| **Context**                | `PascalCase` + `Context`           | `AuthContext`, `ThemeContext`                |
| **Provider Component**     | `PascalCase` + `Provider`          | `AuthProvider`, `ThemeProvider`              |
| **Props interface/type** (TS) | `PascalCase` + `Props`         | `UserCardProps`, `LoginFormProps`            |
| **Event handlers**         | `handle` + PascalCase              | `handleSubmit`, `handleLogoutClick`          |
| **State setter**           | `set` + PascalCase                 | `setUser`, `setIsLoading`                    |
| **CSS/SCSS Module**        | `kebab-case.module.css/scss`       | `user-card.module.scss`, `login-form.module.css` |
| **Test file**              | `*.test.js/ts` hoặc `*.spec.js/ts` | `UserCard.test.tsx`, `login-form.spec.jsx`   |

## 📘 Quy ước đặt tên biến

Biến objectlà **camelCase**,
Biến property là **snake_case**

VD: 

`const objUser = {`
 `first_val: 10,`
 `second_val: 'Hello',`
 `third_val: {`
  `third_first: 1,`
  `third_second: 'Hi'`
 `}`
`}`