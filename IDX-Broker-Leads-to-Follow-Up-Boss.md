Using the BombBomb documentation found here: https://api.followupboss.com/api-documentation/ a POST call is made to pass lead information.

Any custom fields meant for the Lead will need to be added.

This note below was in the Follow Up Boss example php, but I did not need it in my testing.

// depending on your system, you may need to specify CA bundle file
// cURL CA bundle can be downloaded from http://curl.haxx.se/ca/cacert.pem
//curl_setopt($ch, CURLOPT_CAINFO, '/path/to/ca-bundle.crt');

Remember that both IDX Broker and Contactually have API rate limits. Take those limits and any other applications using the two APIs into consideration.