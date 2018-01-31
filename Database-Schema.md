Users
|  Column Name    |   data type   |        details        |
| -------------   | ------------- | --------------------- |
|        id       |    integer    | not null, primary key |
|     username    |     string    |   not null, indexed   |
|     img_url     |     string    |       not null        |
| password_digest |     string    |       not null        |
|  session_token  |     string    |       not null        |
|    created_at   |    datetime   |       not null        |
|    updated_at   |    datetime   |       not null        |

Books
|  Column Name    |   data type   |        details        |
| -------------   | ------------- | --------------------- |
|        id       |    integer    | not null, primary key |
|    book_title   |     string    |   not null, indexed   |
|     img_url     |     string    |       not null        |
|    author_id    |    integer    |   not null, indexed   |
|      tag_id     |    integer    |   not null, indexed   |
|     genre_id    |    integer    |   not null, indexed   |
|    created_at   |    datetime   |       not null        |
|    updated_at   |    datetime   |       not null        |

Genres
|  Column Name    |   data type   |        details        |
| -------------   | ------------- | --------------------- |
|        id       |    integer    | not null, primary key |
|   genre_title   |     string    |   not null, indexed   |
|     img_url     |     string    |       not null        |
|    created_at   |    datetime   |       not null        |
|    updated_at   |    datetime   |       not null        |

Tags
|  Column Name    |   data type   |        details        |
| -------------   | ------------- | --------------------- |
|        id       |    integer    | not null, primary key |
|    tags_title   |     string    |   not null, indexed   |
|     img_url     |     string    |       not null        |
|    created_at   |    datetime   |       not null        |
|    updated_at   |    datetime   |       not null        |
