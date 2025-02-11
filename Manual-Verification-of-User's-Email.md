## Requirements
* SA guaranteed that the email is legitimate 
* WCO UID
## Steps
* Create a .php file along side of init.php
* Paste the code below and change the UUID
`<?php`
`// Init Everything`
`require('init.php');`

`$uid = 'l5pVhok0XfNNMoMY5BKqMdfYX6G2';`

`print_r(updateUserr($uid));`

`function updateUserr($uid){`
    `try {`
        `// Update the user's emailVerified status to true`
        `$updatedUser = $GLOBALS['auth']->updateUser($uid, [`
            `'emailVerified' => true,`
        `]);`
        `return ["status" => true, "response" => $updatedUser, "request" => __FUNCTION__];`
    `} catch (\Kreait\Firebase\Exception\AuthException $e) {`
        `return ["status" => false, "response" => $e->getMessage(), "request" => __FUNCTION__];`
    `} catch (\Kreait\Firebase\Exception\FirebaseException $e) {`
        `return ["status" => false, "response" => $e->getMessage(), "request" => __FUNCTION__];`
    `}`
`};`
`?>`
![image](https://github.com/user-attachments/assets/2021f39a-4897-4371-afe3-baea19e76ba4)
