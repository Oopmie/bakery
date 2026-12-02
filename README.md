Сайтик со свайпером кубом
с ссылкой
CREATE TABLE countries (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    code VARCHAR(10) NOT NULL UNIQUE
);

INSERT INTO countries (name, code) VALUES
    ('Россия', 'RU'),
    ('Беларусь', 'BY'),
    ('Казахстан', 'KZ'),
    ('США', 'US'),
    ('Германия', 'DE'),
    ('Франция', 'FR'),
    ('Япония', 'JP'),
    ('Китай', 'CN'),
    ('Бразилия', 'BR'),
    ('Турция', 'TR');
