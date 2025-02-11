## Requirements
* SA guaranteed that the email is legitimate 
* WCO UID
## Steps
* Create a .php file along side of init.php
* Paste the code below and change the UUID

_<?php_
_// Init Everything_
_require('init.php');_

_$uid = 'l5pVhok0XfNNMoMY5BKqMdfYX6G2';_

_print_r(updateUserr($uid));_

_function updateUserr($uid){_
    _try {_
        _// Update the user's emailVerified status to true_
        _$updatedUser = $GLOBALS['auth']->updateUser($uid, [_
            _'emailVerified' => true,_
        _]);_
        _return ["status" => true, "response" => $updatedUser, "request" => __FUNCTION__];_
    _} catch (\Kreait\Firebase\Exception\AuthException $e) {_
        _return ["status" => false, "response" => $e->getMessage(), "request" => __FUNCTION__];_
    _} catch (\Kreait\Firebase\Exception\FirebaseException $e) {_
        _return ["status" => false, "response" => $e->getMessage(), "request" => __FUNCTION__];_
    _}_
_};_
_?>_
![image](https://github.com/user-attachments/assets/2021f39a-4897-4371-afe3-baea19e76ba4)
