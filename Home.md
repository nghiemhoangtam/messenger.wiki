Welcome to the messenger wiki!
`CREATE TABLE users (`
    `id UUID PRIMARY KEY DEFAULT gen_random_uuid(),`
    `username VARCHAR(50) UNIQUE NOT NULL,`
    `email VARCHAR(255) UNIQUE,`
    `password_hash VARCHAR(255), -- Lưu bcrypt hash nếu đăng ký bằng email/password`
    `phone VARCHAR(20) UNIQUE, -- Tùy chọn`
    `avatar_url TEXT,`
    `is_active BOOLEAN DEFAULT TRUE,`
    `created_at TIMESTAMP DEFAULT NOW(),`
    `updated_at TIMESTAMP DEFAULT NOW()`
`);`