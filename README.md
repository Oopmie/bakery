Сайтик со свайпером кубом
с ссылкой
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name_user VARCHAR(100) NOT NULL UNIQUE,
    password TEXT NOT NULL,
    age_user INT NOT NULL,
    role VARCHAR(50) NOT NULL DEFAULT 'user'
);
