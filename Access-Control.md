## Add a new access control

    1. Add a new file with the File Name matching to the assertion 
       in application/library/Coursepark/AccessControl/Assertion

    2. Add the following code to the entity, depending on the need of Role or Resource
       public function getResourceId()
       {
   		return $this->id;
       }
       public function getRoleId()
       {
   		return $this->id;
       }
	
    3. Add `implements` to the entity file, depending on the need of Role or Resource
       - implements \Zend_Acl_Role_Interface
       - implements \Zend_Acl_Resource_Interface
