* Create isBlueDropEmp method: 
if (from certain IPs for IP) || (IsLogin & primary email addresses end with @bluedrop.com)

* Apply isBlueDropEmp() to all places: e.g. call to analyticsEventTrackingCode();Google Analytics Code, and New AD re-targeting campaign software

    <?php
    Public function isBlueDropEmp($user)
    {
    var $InternalIP = array('192.168.174.1','74.50.230.174');  //192.168.174.1   74.50.230.174
    var $empEmail = '@bluedrop.com';

    if (in_array($_SERVER['REMOTE_ADDR'], $InternalIP) ||
    ($user->id && strpos(strtolower($user->PrimaryEmail->email), $empEmail))) {
        return True;
    } else {
        return False;
    } 
   }
    ?>
    <?php
    if (!isBlueDropEmp($this->identity)) {
        echo $this->analyticsEventTrackingCode();
        }
    ?>
