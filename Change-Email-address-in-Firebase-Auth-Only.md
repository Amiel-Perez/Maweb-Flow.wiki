## Requirements
* SA guaranteed that the email is legitimate 
* UID
## Steps
* Create a .php file along side of init.php
* Paste the code below and change the UUID
* Click 'F5' key to run

```php
<?php
require('init.php');

$uid = 'blahblahblah12345';
$newEmail = 'blah123@email.com';

print_r(updateUserEmailAuth($uid, $newEmail));

function updateUserEmailAuth($uid, $newEmail)
{
    try {
        $updatedUser = $GLOBALS['auth']->updateUser($uid, [
            'email' => $newEmail,
            'emailVerified' => true // optional, but recommended
        ]);

        return [
            'status' => true,
            'uid' => $uid,
            'email' => $updatedUser->email,
            'emailVerified' => $updatedUser->emailVerified
        ];
    } catch (\Kreait\Firebase\Exception\AuthException $e) {
        return ["status" => false, "response" => $e->getMessage(), "request" => __FUNCTION__];
    } catch (\Kreait\Firebase\Exception\FirebaseException $e) {
        return ["status" => false, "response" => $e->getMessage(), "request" => __FUNCTION__];
    }
}

