# Общее описание
Сущность относительной ссылки на файл в `${haermeus.repo}` директории файловой системы.

# Use-case
Каждый ресурс должен содержать в себе закреплённые файлы, мы будем хранить файлы в файловой системе, но для того, чтобы можно было достать нужный файл при запросе ресурса с его файлами, мы будем хранить в базе данных сущность, которая будет хранить путь до файла. Таким образом, потянув ресурс с файлами, мы при желании, сможем достать нужный файл с помощью хранящегося пути до файла.

# Свойства
* `id` - уникальный внутренний идентификатор
* `resourceId` - идентификатор ресурса, к которому закреплён данный файл (many-to-one)
* `relativePath` - относительный путь от `${haermeus.repo}` директории к файлу

# Дополнительно
Примерный sql код создания таблицы
```sql
CREATE TABLE IF NOT EXISTS file_reference (
    id            BIGSERIAL    PRIMARY KEY,
    resource_id   BIGINT       NOT NULL REFERENCES resource (id) ON DELETE CASCADE,
    relative_path VARCHAR(255) NOT NULL
);
```
Примерный код POJO класса
```java
class FileReferenceEntity {
    Long id;
    ResourceEntity resource;
    String relativePath;
}
```