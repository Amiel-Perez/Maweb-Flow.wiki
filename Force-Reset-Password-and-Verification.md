## Requirements
* SA guaranteed that the email is legitimate 
* UID
## Steps
* Create a .php file along side of init.php
* Paste the code below and change the UUID and the temporary password
* Click 'F5' key to run
```php
<?php
// Init Firebase Admin SDK
require('init.php');

$uid = 'blahblah_123';                 // Firebase UID
$tempPassword = 'WebcenterTempPW12345!';      // Choose a strong temp password

print_r(forceResetUser($uid, $tempPassword));

function forceResetUser($uid, $password) {
    try {
        $updatedUser = $GLOBALS['auth']->updateUser($uid, [
            'password' => $password,
            'emailVerified' => true,
        ]);

        return [
            "status" => true,
            "message" => "User password reset and email verified successfully.",
            "uid" => $uid,
            "temporary_password" => $password,
            "request" => __FUNCTION__
        ];

    } catch (\Kreait\Firebase\Exception\AuthException $e) {
        return [
            "status" => false,
            "error" => $e->getMessage(),
            "request" => __FUNCTION__
        ];

    } catch (\Kreait\Firebase\Exception\FirebaseException $e) {
        return [
            "status" => false,
            "error" => $e->getMessage(),
            "request" => __FUNCTION__
        ];
    }
}```