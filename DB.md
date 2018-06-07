## DB migration to local
    (new) fab localvm migrate
    1. cd build/
    2. ruby migrate_sql.rb virtualmachine_full
    3. if the version count mess up, run UPDATE migration_version SET sql_version = ??
    OR
    fab localvm migrate_database
    fab localvm migrate_database:migration_number=326

## BUILD a new 9.6 LOCAL postgres
    docker run --name bln-postgres -p 5432:5432 -e POSTGRES_USER=core -e POSTGRES_DB=core -e POSTGRES_PASSWORD=password -d bluedrop360/postgres-init:9.6-postgis

## BUILD a new 9.6 TEST postgres
    docker run --name bln-api-postgres-test -p 5434:5432 -e POSTGRES_USER=blnapi -e POSTGRES_DB=blnapi -e POSTGRES_PASSWORD=blnapi -d bluedrop360/postgres-init:9.6-postgis

### Report Database ###
    create report database in datagrip

## Role and Permisson

	CREATE ROLE "prod_report_cusw" LOGIN PASSWORD 'password';
	GRANT ALL ON SCHEMA "svhec" TO "prod_report_svhec5";
	GRANT SELECT ON ALL TABLES IN SCHEMA "svhec" TO "prod_report_svhec5"
	
	DO $$
	DECLARE
		orgKey CONSTANT TEXT := 'cusw';
		roleName CONSTANT TEXT := 'prod_report_' || orgKey;
	BEGIN
		IF EXISTS (SELECT 1 FROM pg_roles WHERE rolname = roleName) THEN
		 RAISE notice 'FOUND';
			EXECUTE 'GRANT ALL ON SCHEMA ' || QUOTE_IDENT(orgKey) || ' TO ' || QUOTE_IDENT(roleName);
			EXECUTE 'GRANT SELECT ON ALL TABLES IN SCHEMA ' || QUOTE_IDENT(orgKey) || ' TO ' || QUOTE_IDENT(roleName);
		ELSE
			RAISE notice 'NOT FOUND';
		END IF;
	END
	$$;
	;

## Import CSV to Production
    - ssh erin@xxx.xx.xxx.xxx
    - cd /home/erin/csv
    - https://github.com/CoursePark/coursepark/pull/1264    
    - (newer one) db/sql/00321_import_dreambuilder_questions.sql

## latest Fab commands
    - fab localvm clone_latest
    - fab localvm reset_database
    - fab localvm migrate
    - fab localvm build_translations
    - fab localvm migrate:migration_number=478

## some useful script

    * add course and bundle - https://github.com/CoursePark/coursepark/pull/914
    select "grouping"."id",
          json_array_elements(("statement"."statement"#>'{context,contextActivities,grouping}')::JSON)#>>'{id}'
    from "statement"
    left JOIN JSON_TO_RECORDSET(("statement"."statement"#>'{context,contextActivities,grouping}')::JSON)
	AS grouping("id" TEXT, "objectType" TEXT) ON 1 = 1
    where "statementId"= '4018942e-7f35-4097-928a-5bccd5fe426

## insert statement

    INSERT INTO cp_training_area_settings(training_area_id, setting_id, value, created_at, updated_at,deleted)
	SELECT t.id,s.id,1,now(),now(),FALSE
	FROM cp_training_area t
	CROSS JOIN cp_settings s
	LEFT JOIN cp_training_area_settings ts2 ON ts2.training_area_id = t.id AND ts2.setting_id = s.id
	WHERE ts2.training_area_id IS NULL AND t.name = 'SkillsonlineNS' AND s.name = 'nonfree_warning';

## update statement

    UPDATE cp_course c
    SET publisher_id = (select id from cp_publisher where publisher='Smart')
    FROM cp_course c2
    JOIN cp_training_area_training_area tata ON tata.primary_training_area_id=c2.source_training_area_id AND secondary_training_area_id=2195
    WHERE c2.id = c.id and c2.publisher_id is null;

    UPDATE cp_training_area_course tac
    SET training_area_id = 1452
    FROM cp_course c
    WHERE c.id = tac.course_id
        AND c.title = 'SMART Training Bundle';

    UPDATE cp_training_area_user_role taur
    SET training_area_id = 1452
    FROM cp_user u
    LEFT JOIN cp_training_area_user_role taur2 ON taur2.training_area_id = 1452 AND taur2.user_id = u.id
    WHERE taur.training_area_id = 1478
        AND u.id = taur.user_id
        AND u.campus_uid IS NOT NULL
        AND taur2.id IS NULL;

## initiate a querybuilder object
This is the normal way to create a query builder instance if the queryBuilder class exists in the queryBuilder folder. If none exists, you can still use the Doctrine queryBuilder for an entity by using something like:

    $qb = self::$em
        ->getRepository('CoursePark\Entity\LearningNetworkDomain')
        ->createQueryBuilder('learningNetworkDomain');

## Note

    * el($qb->getQuery()->getSql());
    * el($lastViewed->toArray());
    * echo var_export($user->activationDate, true) . PHP_EOL;
    * to avoid gotten lazy loaded, retrieve the entity in the query (e.g. https://github.com/CoursePark/coursepark/commit/1b235963ae6fc20ac71d21c5e0838ef511207012)	
    * to dump an entity: Doctrine\Common\Util\Debug::dump($courseRating);
    * Zend_Debug::dump($emails, $label = null, $echo = true); die;
    * Constraint keys should not add as a entity property (i.e. CourseRating does not have course_id or user_id)
    * To compare with a boolean type column, we should use string 'true' or 'false'.
    * set ASCII coding in eclipse
    * pgpass ~/sites/coursepark/vendor/puppet/files/local/home/pgpass ~/.pgpass
    * SELECT merge_accounts('primaryemail@domain.com', 'duplicateaccount@domain.com');
    * RAISE NOTICE 'newPosition = %, currentPosition = %, givenItemId = %', newPosition, currentPosition, givenItemId;
    * RAISE EXCEPTION 'newPosition = %, currentPosition = %, givenItemId = %, lastItemPositionToMove = %, lastItemPositionToUpdate = %, ', newPosition, currentPosition, givenItemId, lastItemPositionToMove, lastItemPositionToUpdate;

## psql
    * psql postgres://blnapi:blnapi@postgres.bluedrop.dev/blnapi
    * blnapi=# \q
	
## Disable trigger
    * ALTER TABLE cp_user DISABLE TRIGGER ALL

# Password

    CREATE EXTENSION pgcrypto;
    INSERT INTO "userPassword" ("userId", "password")
    VALUES (464, CRYPT('tennis', GEN_SALT('bf', 10)))
    ;

## GET production db link

    * echo $(heroku config:get DATABASE_URL -a bln-api) 
    * heroku config:get DATABASE_URL -a qc-bln-api   (get qc DB link)
    * heroku config:get DATABASE_URL -a qc-bln-report

# get QC Database link
    * bln-cluster-kube
    * util/secret.js get qc api-v1 DATABASE_URL

# QC nightly refresh

    * https://bitbucket.org/coursepark/bln-cluster-kube/pull-requests/315/re-enable-qc-databases-nightly-refresh-as/diff
    * git log -p -G suspend environments/qc/db-core-pg-restore.yaml (check db refresh enable/disable)


## Tools

    * EXPLAIN (ANALYZE, BUFFERS) SELECT *...