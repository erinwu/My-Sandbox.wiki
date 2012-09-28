* Disable course launch
    https://github.com/CoursePark/coursepark/pull/870
* Translation Factory
    https://github.com/CoursePark/coursepark/commit/91fb62cb8fb813ad94124fac35b3140bef81f9e6
* Tooltip
    https://github.com/CoursePark/coursepark/commit/1b97cd0b8eb34d29a801c1744ce24fd653391623
* Zend form 1
    https://github.com/CoursePark/coursepark/commit/773ff0ec5d77bfd1008a5f83400688452c3cfb7d
* Zend form 2
    https://github.com/CoursePark/coursepark/commit/908e7d9beed90ac091b0612fbb725ae6fed5f260#diff-3
* Landing page
    https://github.com/CoursePark/coursepark/pull/1134
* Gritter Mesage
    https://github.com/CoursePark/coursepark/pull/1147
* UI - Add a box
    https://github.com/CoursePark/coursepark/pull/1195
* UI - Add loading animation 
    https://github.com/CoursePark/coursepark/pull/1247

### Db script
* LN Public or Private
    https://github.com/CoursePark/coursepark/pull/969
* DB update statement
    https://github.com/CoursePark/coursepark/pull/991
* active users statistics 
    https://serebra.jira.com/browse/CP-383
* remove duplicate records
    https://github.com/CoursePark/coursepark/pull/1057
* create a temp table for a later use
    https://github.com/CoursePark/coursepark/pull/1063
* get public/private bundles
    > select cb.bundle_id, count(distinct ta.id), count(distinct ta2.id)
    > from cp_course_bundles cb
    > join cp_training_area_course tac on tac.course_id = cb.bundle_id
    > join cp_training_area ta on ta.id = tac.training_area_id
    > left join cp_training_area ta2 on ta2.public_visibility = 0 and ta2.id = tac.training_area_id
    > group by cb.bundle_id
    > having count(ta2.id) > 0

###Cron Task
* schedule one
    https://github.com/CoursePark/puppet/commit/f9461ae094dc9810d198db351bfea20acc037de2 &
    https://github.com/CoursePark/puppet/commit/d1fc615b7dc055cff4a34dda9db232a39196beb7

### Unit Test
* Watir rspec testing infrastructure
    https://github.com/CoursePark/coursepark/pull/1022/files

### API
* Create API key
    https://serebra.jira.com/browse/CP-94

### Performance
* Profiler
    https://github.com/CoursePark/coursepark/pull/1226