## Add a new access control

    1. Add a new file with the File Name matching to the assertion 
       in application/library/Coursepark/AccessControl/Assertion
    2. Add the following code to the entities
    > public function getResourceId()
    > {
		return $this->id;
	}`
    3. Add `extends` to the entity file
