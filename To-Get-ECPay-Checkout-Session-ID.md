# To Get ECPay Checkout Session ID

1. paste the code to test.php
2. install to project/modulesrc/php "composer require ecpay/sdk"
3. replace hashKey, hashIv, merchantId and merchantTradeNo
4. switch url for sandbox or live url

```
<?php
require 'vendor/autoload.php';

use Ecpay\Sdk\Factories\Factory;

// !Replace these values with your actual hashKey and hashIv
$factory = new Factory([
    'hashKey' => 'pwFHCqoQZGmho4w6',
    'hashIv'  => 'EkRm7iFT261dpevs',
]);

$postService = $factory->create('PostWithAesJsonResponseService');

// !Replace these values with your actual MerchantID and MerchantTradeNo
$merchantId = '3002607';
$merchantTradeNo = 'ECPAY6ac5b4401c1ab';

$data = [
    'MerchantID'      => $merchantId,
    'MerchantTradeNo' => $merchantTradeNo,
];

$input = [
    'MerchantID' => $merchantId,
    'RqHeader' => [
        'Timestamp' => time(),
    ],
    'Data' => $data,
];

// !Replace with the appropriate endpoint based on your environment (sandbox or live)
// $url = 'https://ecpayment.ecpay.com.tw/1.0.0/Cashier/QueryTrade'; // live endpoint
$url = 'https://ecpayment-stage.ecpay.com.tw/1.0.0/Cashier/QueryTrade'; // sandbox endpoint


try {
    $response = $postService->post($input, $url);

    // Debug response
    echo '<pre>';
    print_r($response);
    echo '</pre>';

    if (($response['Data']['RtnCode'] ?? 0) != 1) {
        throw new Exception(
            'ECPay QueryTrade failed: ' .
            ($response['Data']['RtnMsg'] ?? 'Unknown error')
        );
    }

    // Get CustomField
    $customField = $response['Data']['CustomField'] ?? null;

    if (!$customField) {
        echo 'CustomField not found.';
        exit;
    }

    // CustomField is JSON stored as a string
    $customData = json_decode($customField, true);

    if (json_last_error() !== JSON_ERROR_NONE) {
        throw new Exception(
            'Invalid CustomField JSON: ' . json_last_error_msg()
        );
    }

    echo '<pre>';
    print_r($customData);
    echo '</pre>';

    // Individual values
    $siteName = $customData['site_name'] ?? null;
    $sessionId = $customData['session_id'] ?? null;
    $paymentGateway = $customData['payment_gateway'] ?? null;

    echo 'Site Name: ' . $siteName . '<br>';
    echo 'Session ID: ' . $sessionId . '<br>';
    echo 'Payment Gateway: ' . $paymentGateway . '<br>';

} catch (\Throwable $e) {

    echo '<pre>';
    echo 'Error: ' . $e->getMessage();
    echo '</pre>';
}

```