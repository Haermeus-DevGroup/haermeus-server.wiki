# Общее описание
Сущность каталога, за которым закреплены ресурсы и подкаталоги

# Use-case
Ну тут, я думаю, всё очевидно.

# Свойства
* `id` - уникальный внутренний идентификатор
* `parentSectionId` - идентификатор родительского каталога, к которому закреплён данный (many-to-one)
* `title` - заголовок каталога (название папки)

# Дополнительно
Примерный sql код создания таблицы
```sql
CREATE TABLE IF NOT EXISTS section (
    id                BIGSERIAL    PRIMARY KEY,
    parent_section_id BIGINT       REFERENCES section (id) ON DELETE SET NULL,
    title             VARCHAR(150)
);
```
Примерный код POJO класса
```java
class SectionEntity {
    Long id;
    SectionEntity parent;
    String title;
}
```