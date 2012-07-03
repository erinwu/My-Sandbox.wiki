## Add a new column to a table

    0. **use Notepad to edit all sql files**
    1. db/sql/ (where your sql migrations go for adding the column)
    2. tests/schema.sql (add the column in here for unit testing)
    3. update the entity

## Create backup tables / restore
    CREATE TABLE cp_user_notification_reference_bak AS SELECT * FROM cp_user_notification_reference;
    UPDATE cp_notification AS n SET  "desc" = (SELECT "desc" FROM cp_notification_bak b WHERE b.id = n.id)

## DB migration to local
    1. cd build/
    2. ruby migrate_sql.rb virtualmachine_full
    3. if the version count mess up, run UPDATE migration_version SET sql_version = ??

## To restart postgresql on VM
    :> sudo service postgresql restart

## Re-install DB on VM **(New)**
    - fab localvm2 clone_live_database (under build folder)    
    - fab localvm clone_live_database (under build folder)

## Re-install DB on VM **(Old)**
    - https://github.com/CoursePark/coursepark/wiki/Database-replication
    - (fab replicate_db:obfuscate_emails=True)
    - if the source is from staging.coursepark.com DB: staging_coursepark, temporary change the pg_dump first username in the fabfile.py (around line 737)
    - (if needed, add a line in ~/.pgpass since Staging is using different authentication.

## Re-install DB on VM (Old)
    1. pgadmin - drop the whole DB
    2. :>cd ~/sites/coursepark/build
    3. :>fab -c local.cfg replicate_db:source_host=courseparkdev,source_db=coursepark,destination_host=localhost,destination_db=coursepark_full
    4. :>ruby migrate_sql.rb virtualmachine_full

## some useful script

    * add course and bundle - https://github.com/CoursePark/coursepark/pull/914

## Note

    * el($qb->getQuery()->getSql());
    * el($lastViewed->toArray());
    * to avoid gotten lazy loaded, retrieve the entity in the query (e.g. https://github.com/CoursePark/coursepark/commit/1b235963ae6fc20ac71d21c5e0838ef511207012)	
    * to dump an entity: Doctrine\Common\Util\Debug::dump($courseRating);
    * Zend_Debug::dump($emails, $label = null, $echo = true); die;
    * Constraint keys should not add as a entity property (i.e. CourseRating does not have course_id or user_id)
    * To compare with a boolean type column, we should use string 'true' or 'false'.
    * set ASCII coding in eclipse