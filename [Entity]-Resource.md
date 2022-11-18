# Общее описание
Сущность ресурса каталога является некоторым подобием контейнера информации.

# Use-case
Каталог, помимо подкаталогов, состоит из ресурсов, которые удобно хранят информацию (файлы, текст, картинки) на какую-то конкретную тему.

# Свойства
* `id` - уникальный внутренний идентификатор
* `sectionId` - идентификатор каталога, к которому закреплён данный ресурс (many-to-one)
* `title` - заголовок ресурса, как правило, краткое описание содержания
* `content` - текстовое содержимое, как правило, статья/заметка/описание
* `cover` - де-юре, обложка статьи, де-факто, один из файлов, закреплённых за ресурсом
* `files` - файлы, закреплённые за ресурсом (one-to-many, ресурс сам про них не знает!)

# Дополнительно
Примерный sql код создания таблицы
```sql
CREATE TABLE IF NOT EXISTS resource (
    id             BIGSERIAL      PRIMARY KEY,
    section_id     BIGINT         REFERENCES section (id) ON DELETE SET NULL,
    title          VARCHAR(150),
    content        VARCHAR(1023),
    cover_file_ref BIGINT         REFERENCES file_reference (id) ON DELETE SET NULL
);
```

Примерный вид POJO:
```java
class ResourceEntity {
    Long id;
    SectionEntity parent;
    String title;
    String content;
    List<FileReferenceEntity> files;
    FileReferenceEntity cover;
}
```