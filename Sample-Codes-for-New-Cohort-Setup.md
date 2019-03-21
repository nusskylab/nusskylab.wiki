For database backup:
~~~~
pg_dump -c nusskylab -U nusskylab > db_nusskylab_20190321.sql
pg_dump -c nusskylab_dev -U nusskylab > db_nusskylab_dev_20190321.sql
pg_dump -f db_nusskylab_dev_data_20190321.dump --format=c --data-only --no-owner -T users -T users_id_seq -T schema_migrations -U nusskylab nusskylab_dev
pg_dump -f db_nusskylab_data_20190321.dump --format=c --data-only --no-owner -T users -T users_id_seq -T schema_migrations -U nusskylab nusskylab
~~~~~

For Student registration status update:
~~~~~
psql nusskylab -d nusskylab
select * from students where cohort=2019;
UPDATE students SET is_pending = FALSE where cohort=2019;
~~~~~