src/
│── modules/                  # Các module chính
│   ├── auth/                 # Xác thực & JWT
│   │   ├── dto/              # DTOs cho Auth
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   ├── auth.module.ts
│   ├── users/                # Quản lý người dùng
│   │   ├── dto/
│   │   ├── schemas/          # MongoDB Schemas
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   ├── users.module.ts
│   ├── messages/             # Quản lý tin nhắn
│   │   ├── dto/
│   │   ├── schemas/
│   │   ├── messages.gateway.ts  # WebSocket xử lý tin nhắn
│   │   ├── messages.service.ts
│   │   ├── messages.module.ts
│   ├── conversations/        # Quản lý cuộc trò chuyện (1-1, nhóm)
│   │   ├── schemas/
│   │   ├── conversations.controller.ts
│   │   ├── conversations.service.ts
│   │   ├── conversations.module.ts
│   ├── friends/              # Kết bạn
│   │   ├── schemas/
│   │   ├── friends.controller.ts
│   │   ├── friends.service.ts
│   │   ├── friends.module.ts
│── common/                   # Helper, pipes, guards, filters
│   ├── filters/
│   ├── guards/
│   ├── decorators/
│── config/                   # Cấu hình (DB, Auth, Redis, Socket)
│── database/                 # Quản lý kết nối DB
│   ├── schemas/
│   ├── seeders/
│── main.ts                   # Khởi động app
│── app.module.ts              # Module chính