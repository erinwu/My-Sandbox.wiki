## Add a new column to a table

    0. **use Notepad to edit all sql files**
    1. db/sql/ (where your sql migrations go for adding the column)
    2. tests/schema.sql (add the column in here for unit testing)
    3. update the entity

## Note

    * to dump an entity; use Doctrine\Common\Util\Debug::dump($courseRating);
    * Constraint keys should not add as a entity property (i.e. CourseRating does not have course_id or user_id)
    * To compare with a boolean type column, we should use string 'true' or 'false'.
