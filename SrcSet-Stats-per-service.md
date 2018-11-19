This page has stats for the browser figures that do not support srcset per service. Values are produced from [this file](https://github.com/pjlee11/data-crunching/blob/42e4b18d39cc92a0ed5b2be38fda4c3db803001b/getSrcSetSupport.js) where the browser checks invoked by `passesRequirements()` are inferred from https://caniuse.com/#search=srcset. This data gives context to the [responsive image investigation](https://github.com/BBC-News/simorgh/pull/899)

![image](https://user-images.githubusercontent.com/7791726/48619856-b6bc6900-e995-11e8-8705-2b671345577f.png)

This [codepen](https://codepen.io/phil-lee/full/aQNvmN) should be used for testing as it gives visual context to which `.jpg` is being rendered based on the 4 variations of `src`, `srcset`, `<noscript>src</noscript>` and `<noscript>srcset</noscript>`.

Based on the [per service breakdown of browser and their service viewership percentage](https://github.com/BBC-News/simorgh/wiki/SrcSet-Stats-per-service#per-service-breakdown-of-browser-and-their-service-viewership-percentage) the following table highlights per service what we should be optimising for based on October 2018 stats. 

| Service                     | Optimise for |
| --------------------------- | ------------ |
| news                  | Dektop   |
| news-cymru                  | Desktop |
| news-gnl-japanese                  | Desktop  |
| news-naidheachdan                  | Desktop   |
| news-ws-afaanoromoo                  | Mobile    |
| news-ws-afrique                  | Mobile     | 
| news-ws-amharic                  | Mobile     |
| news-ws-arabic                  | Mobile      | 
| news-ws-azeri                  | Mobile        | 
| news-ws-bengali                  | Mobile      | 
| news-ws-burmese                  | Mobile      | 
| news-ws-gahuza                  | Mobile       | 
| news-ws-gujarati                  | Mobile     |
| news-ws-hausa                  | Mobile        | 
| news-ws-hindi                  | Mobile       | 
| news-ws-igbo                  | Mobile        | 
| news-ws-indonesia                  | Mobile     | 
| news-ws-korean                  | Desktop       | 
| news-ws-kyrgyz                  | Mobile        | 
| news-ws-marathi                  | Mobile       | 
| news-ws-mundo                  | Desktop         | 
| news-ws-nepali                  | Mobile         | 
| news-ws-pashto                  | Mobile         | 
| news-ws-persian                  | Desktop       | 
| news-ws-pidgin                  | Mobile         | 
| news-ws-portuguese                  | Desktop      | 
| news-ws-punjabi                  | Mobile          | 
| news-ws-russian                  | Desktop         | 
| news-ws-serbian                  | Mobile          | 
| news-ws-sinhala                  | Desktop         | 
| news-ws-somali                  | Mobile          | 
| news-ws-swahili                  | Mobile        | 
| news-ws-tamil                  | Mobile          | 
| news-ws-telugu                  | Mobile         | 
| news-ws-tigrinya                  | Mobile        | 
| news-ws-turkce                  | Mobile           | 
| news-ws-ukchina                  | Desktop        | 
| news-ws-ukrainian                  | Mobile        | 
| news-ws-urdu                  | Mobile           | 
| news-ws-uzbek                  | Mobile          | 
| news-ws-vietnamese                  | Desktop       | 
| news-ws-yoruba                  | Mobile           | 
| news-ws-zhongwen                  | Desktop         | 

## Per service breakdown of Browser and their service viewership percentage

| Service                     | Browser           | Percentage |
| --------------------------- | ----------------- | ---------- |
| news                  | Opera Mini         | 1.250 |
| news                  | IE         | 5.582 |
| news                  | Edge         | 0.400 |
| news                  | Safari         | 0.278 |
| news                  | Android Browser         | 0.172 |
| news-cymru                  | Edge         | 0.718 |
| news-cymru                  | IE         | 8.991 |
| news-cymru                  | Android Browser         | 0.218 |
| news-cymru                  | Opera Mini         | 0.087 |
| news-cymru                  | Safari         | 0.294 |
| news-cymru                  | BlackBerry Browser         | 0.065 |
| news-gnl-japanese                  | Safari         | 0.219 |
| news-gnl-japanese                  | Edge         | 0.094 |
| news-gnl-japanese                  | IE         | 11.592 |
| news-gnl-japanese                  | Android Browser         | 0.528 |
| news-naidheachdan                  | Safari         | 0.838 |
| news-naidheachdan                  | Opera Mini         | 0.384 |
| news-naidheachdan                  | Edge         | 0.524 |
| news-naidheachdan                  | IE         | 7.714 |
| news-naidheachdan                  | Android Browser         | 0.279 |
| news-ws-afaanoromoo                  | Edge         | 1.672 |
| news-ws-afaanoromoo                  | Opera Mini         | 22.368 |
| news-ws-afaanoromoo                  | IE         | 1.929 |
| news-ws-afaanoromoo                  | Android Browser         | 1.540 |
| news-ws-afaanoromoo                  | Safari         | 0.088 |
| news-ws-afrique                  | Opera Mini         | 26.660 |
| news-ws-afrique                  | BlackBerry Browser         | 0.072 |
| news-ws-afrique                  | Edge         | 0.199 |
| news-ws-afrique                  | IE         | 1.740 |
| news-ws-afrique                  | Android Browser         | 1.257 |
| news-ws-afrique                  | Safari         | 0.109 |
| news-ws-amharic                  | Opera Mini         | 13.646 |
| news-ws-amharic                  | IE         | 2.601 |
| news-ws-amharic                  | Edge         | 1.269 |
| news-ws-amharic                  | Safari         | 0.109 |
| news-ws-amharic                  | Android Browser         | 2.513 |
| news-ws-arabic                  | Opera Mini         | 1.870 |
| news-ws-arabic                  | Edge         | 0.209 |
| news-ws-arabic                  | Safari         | 0.207 |
| news-ws-arabic                  | IE         | 1.452 |
| news-ws-arabic                  | Android Browser         | 1.391 |
| news-ws-azeri                  | Opera Mini         | 2.379 |
| news-ws-azeri                  | Safari         | 0.142 |
| news-ws-azeri                  | IE         | 0.446 |
| news-ws-azeri                  | Android Browser         | 1.452 |
| news-ws-bengali                  | Opera Mini         | 8.534 |
| news-ws-bengali                  | Edge         | 0.159 |
| news-ws-bengali                  | IE         | 0.397 |
| news-ws-bengali                  | Android Browser         | 1.739 |
| news-ws-burmese                  | IE         | 0.323 |
| news-ws-burmese                  | Safari         | 0.120 |
| news-ws-burmese                  | Opera Mini         | 0.231 |
| news-ws-burmese                  | Android Browser         | 3.269 |
| news-ws-gahuza                  | Opera Mini         | 32.928 |
| news-ws-gahuza                  | IE         | 1.598 |
| news-ws-gahuza                  | BlackBerry Browser         | 0.061 |
| news-ws-gahuza                  | Safari         | 0.183 |
| news-ws-gahuza                  | Edge         | 0.396 |
| news-ws-gahuza                  | Android Browser         | 1.187 |
| news-ws-gujarati                  | Android Browser         | 0.207 |
| news-ws-gujarati                  | Opera Mini         | 0.098 |
| news-ws-hausa                  | Opera Mini         | 79.535 |
| news-ws-hausa                  | IE         | 0.243 |
| news-ws-hausa                  | BlackBerry Browser         | 0.110 |
| news-ws-hausa                  | Safari         | 0.092 |
| news-ws-hausa                  | Android Browser         | 0.881 |
| news-ws-hindi                  | Opera Mini         | 2.293 |
| news-ws-hindi                  | Edge         | 0.082 |
| news-ws-hindi                  | IE         | 0.712 |
| news-ws-hindi                  | Android Browser         | 0.465 |
| news-ws-igbo                  | Android Browser         | 2.649 |
| news-ws-igbo                  | Opera Mini         | 6.486 |
| news-ws-igbo                  | IE         | 0.475 |
| news-ws-igbo                  | BlackBerry Browser         | 0.183 |
| news-ws-igbo                  | Safari         | 0.183 |
| news-ws-indonesia                  | Opera Mini         | 4.245 |
| news-ws-indonesia                  | BlackBerry Browser         | 0.115 |
| news-ws-indonesia                  | Safari         | 0.142 |
| news-ws-indonesia                  | Edge         | 0.085 |
| news-ws-indonesia                  | Android Browser         | 1.045 |
| news-ws-indonesia                  | IE         | 0.373 |
| news-ws-korean                  | IE         | 8.626 |
| news-ws-korean                  | Android Browser         | 0.226 |
| news-ws-kyrgyz                  | Opera Mini         | 1.672 |
| news-ws-kyrgyz                  | IE         | 0.678 |
| news-ws-kyrgyz                  | Android Browser         | 1.235 |
| news-ws-kyrgyz                  | Edge         | 0.073 |
| news-ws-kyrgyz                  | Safari         | 0.121 |
| news-ws-marathi                  | Opera Mini         | 0.819 |
| news-ws-marathi                  | IE         | 0.303 |
| news-ws-marathi                  | Android Browser         | 0.611 |
| news-ws-mundo                  | Opera Mini         | 0.136 |
| news-ws-mundo                  | IE         | 1.130 |
| news-ws-mundo                  | Safari         | 0.267 |
| news-ws-mundo                  | Edge         | 0.174 |
| news-ws-mundo                  | Android Browser         | 0.486 |
| news-ws-nepali                  | Opera Mini         | 1.319 |
| news-ws-nepali                  | IE         | 0.231 |
| news-ws-nepali                  | Safari         | 0.056 |
| news-ws-nepali                  | Android Browser         | 1.058 |
| news-ws-pashto                  | Opera Mini         | 1.792 |
| news-ws-pashto                  | IE         | 2.155 |
| news-ws-pashto                  | Android Browser         | 1.643 |
| news-ws-pashto                  | Safari         | 0.256 |
| news-ws-pashto                  | Edge         | 0.438 |
| news-ws-persian                  | Edge         | 0.213 |
| news-ws-persian                  | IE         | 2.282 |
| news-ws-persian                  | Opera Mini         | 0.781 |
| news-ws-persian                  | Safari         | 0.186 |
| news-ws-persian                  | Android Browser         | 1.051 |
| news-ws-pidgin                  | Opera Mini         | 5.539 |
| news-ws-pidgin                  | IE         | 0.718 |
| news-ws-pidgin                  | BlackBerry Browser         | 0.141 |
| news-ws-pidgin                  | Android Browser         | 0.359 |
| news-ws-pidgin                  | Safari         | 0.059 |
| news-ws-pidgin                  | Edge         | 0.100 |
| news-ws-portuguese                  | Opera Mini         | 0.132 |
| news-ws-portuguese                  | IE         | 1.066 |
| news-ws-portuguese                  | Edge         | 0.231 |
| news-ws-portuguese                  | Safari         | 0.132 |
| news-ws-portuguese                  | Android Browser         | 0.531 |
| news-ws-punjabi                  | IE         | 0.089 |
| news-ws-punjabi                  | Opera Mini         | 0.305 |
| news-ws-punjabi                  | Android Browser         | 0.756 |
| news-ws-russian                  | IE         | 2.217 |
| news-ws-russian                  | Opera Mini         | 0.314 |
| news-ws-russian                  | Safari         | 0.242 |
| news-ws-russian                  | Android Browser         | 0.557 |
| news-ws-russian                  | Edge         | 0.204 |
| news-ws-serbian                  | Edge         | 0.154 |
| news-ws-serbian                  | Android Browser         | 1.368 |
| news-ws-serbian                  | Opera Mini         | 0.121 |
| news-ws-serbian                  | Safari         | 0.065 |
| news-ws-serbian                  | IE         | 0.664 |
| news-ws-sinhala                  | Edge         | 0.313 |
| news-ws-sinhala                  | Android Browser         | 1.091 |
| news-ws-sinhala                  | Opera Mini         | 0.466 |
| news-ws-sinhala                  | Safari         | 0.140 |
| news-ws-sinhala                  | IE         | 1.930 |
| news-ws-somali                  | Opera Mini         | 6.497 |
| news-ws-somali                  | IE         | 0.912 |
| news-ws-somali                  | Edge         | 0.190 |
| news-ws-somali                  | Android Browser         | 0.773 |
| news-ws-somali                  | Safari         | 0.126 |
| news-ws-swahili                  | Opera Mini         | 35.538 |
| news-ws-swahili                  | Edge         | 0.104 |
| news-ws-swahili                  | Android Browser         | 2.954 |
| news-ws-swahili                  | IE         | 0.689 |
| news-ws-swahili                  | BlackBerry Browser         | 0.058 |
| news-ws-swahili                  | Safari         | 0.133 |
| news-ws-tamil                  | Opera Mini         | 1.680 |
| news-ws-tamil                  | Android Browser         | 0.477 |
| news-ws-tamil                  | Edge         | 0.108 |
| news-ws-tamil                  | Safari         | 0.065 |
| news-ws-tamil                  | IE         | 0.720 |
| news-ws-telugu                  | Android Browser         | 0.315 |
| news-ws-telugu                  | Opera Mini         | 0.334 |
| news-ws-telugu                  | IE         | 0.189 |
| news-ws-tigrinya                  | Edge         | 1.786 |
| news-ws-tigrinya                  | Opera Mini         | 2.967 |
| news-ws-tigrinya                  | IE         | 3.018 |
| news-ws-tigrinya                  | Safari         | 0.060 |
| news-ws-tigrinya                  | Android Browser         | 2.015 |
| news-ws-turkce                  | Safari         | 0.196 |
| news-ws-turkce                  | IE         | 1.253 |
| news-ws-turkce                  | Android Browser         | 1.257 |
| news-ws-turkce                  | Opera Mini         | 0.376 |
| news-ws-turkce                  | Edge         | 0.076 |
| news-ws-ukchina                  | Edge         | 0.100 |
| news-ws-ukchina                  | Safari         | 0.244 |
| news-ws-ukchina                  | IE         | 2.242 |
| news-ws-ukchina                  | Android Browser         | 0.112 |
| news-ws-ukrainian                  | Opera Mini         | 1.167 |
| news-ws-ukrainian                  | Safari         | 0.150 |
| news-ws-ukrainian                  | IE         | 0.928 |
| news-ws-ukrainian                  | Edge         | 0.301 |
| news-ws-ukrainian                  | Android Browser         | 0.522 |
| news-ws-urdu                  | IE         | 1.687 |
| news-ws-urdu                  | Opera Mini         | 2.747 |
| news-ws-urdu                  | Safari         | 0.137 |
| news-ws-urdu                  | Android Browser         | 1.757 |
| news-ws-urdu                  | Edge         | 0.120 |
| news-ws-uzbek                  | Opera Mini         | 11.235 |
| news-ws-uzbek                  | IE         | 0.789 |
| news-ws-uzbek                  | Safari         | 0.449 |
| news-ws-uzbek                  | Edge         | 0.121 |
| news-ws-uzbek                  | Android Browser         | 4.955 |
| news-ws-vietnamese                  | Safari         | 0.529 |
| news-ws-vietnamese                  | Opera Mini         | 0.672 |
| news-ws-vietnamese                  | IE         | 2.350 |
| news-ws-vietnamese                  | Android Browser         | 0.167 |
| news-ws-vietnamese                  | Edge         | 0.170 |
| news-ws-vietnamese                  | BlackBerry Browser         | 0.106 |
| news-ws-yoruba                  | Opera Mini         | 9.196 |
| news-ws-yoruba                  | Android Browser         | 2.893 |
| news-ws-yoruba                  | BlackBerry Browser         | 0.063 |
| news-ws-yoruba                  | Safari         | 0.078 |
| news-ws-yoruba                  | Edge         | 0.063 |
| news-ws-yoruba                  | IE         | 0.219 |
| news-ws-zhongwen                  | IE         | 3.068 |
| news-ws-zhongwen                  | Android Browser         | 0.133 |
| news-ws-zhongwen                  | Safari         | 0.241 |
| news-ws-zhongwen                  | Edge         | 0.079 |

## Per service breakdown of OS and Browser and their service viewership percentage

| Service                     | OS - Browser & Version           | Percentage |
| --------------------------- | ----------------- | ---------- |
| news                  | Windows Phone 10 - Edge 15.x        | 0.067 |
| news                  | Windows 8 - IE 11.x        | 0.733 |
| news                  | Windows 10 - Edge 14.x        | 0.091 |
| news                  | Android - Opera Mini 36.x        | 0.104 |
| news                  | iOS 7 - Safari 7.x        | 0.115 |
| news                  | Windows Phone 8 - IE 11.x        | 0.115 |
| news                  | Windows 10 - Edge 15.x        | 0.124 |
| news                  | Windows 10 - IE 11.x        | 1.355 |
| news                  | Android 4 - Android Browser 4.x        | 0.151 |
| news                  | Java - Opera Mini 4.x        | 0.211 |
| news                  | Android - Opera Mini 7.x        | 0.229 |
| news                  | Unspecified - Opera Mini 4.x        | 0.286 |
| news                  | Windows 7 - IE 11.x        | 3.270 |
| news-cymru                  | Windows Phone 10 - Edge 15.x        | 0.076 |
| news-cymru                  | Windows Phone 8 - IE 11.x        | 0.098 |
| news-cymru                  | Windows 8 - IE 11.x        | 1.186 |
| news-cymru                  | Windows 10 - Edge 14.x        | 0.152 |
| news-cymru                  | Android 4 - Android Browser 4.x        | 0.196 |
| news-cymru                  | iOS 7 - Safari 7.x        | 0.196 |
| news-cymru                  | Windows 10 - IE 11.x        | 2.351 |
| news-cymru                  | Windows 10 - Edge 15.x        | 0.359 |
| news-cymru                  | Windows 7 - IE 11.x        | 5.138 |
| news-gnl-japanese                  | Windows 8 - IE 11.x        | 1.600 |
| news-gnl-japanese                  | Windows 10 - IE 11.x        | 4.152 |
| news-gnl-japanese                  | Android 4 - Android Browser 4.x        | 0.496 |
| news-gnl-japanese                  | Windows 7 - IE 11.x        | 5.640 |
| news-gnl-japanese                  | Windows 7 - IE 9.x        | 0.070 |
| news-gnl-japanese                  | iOS 7 - Safari 7.x        | 0.070 |
| news-gnl-japanese                  | Windows 7 - IE 10.x        | 0.075 |
| news-naidheachdan                  | iOS 7 - Safari 7.x        | 0.279 |
| news-naidheachdan                  | Windows 7 - IE 11.x        | 4.747 |
| news-naidheachdan                  | Java - Opera Mini 8.x        | 0.070 |
| news-naidheachdan                  | Windows 10 - Edge 14.x        | 0.070 |
| news-naidheachdan                  | Windows Phone 10 - Edge 14.x        | 0.070 |
| news-naidheachdan                  | Windows Phone 10 - Edge 15.x        | 0.070 |
| news-naidheachdan                  | iOS 6 - Safari 6.x        | 0.070 |
| news-naidheachdan                  | Windows 8 - IE 11.x        | 0.698 |
| news-naidheachdan                  | Windows 7 - IE 9.x        | 0.105 |
| news-naidheachdan                  | Android 4 - Android Browser 4.x        | 0.140 |
| news-naidheachdan                  | Windows Phone 8 - IE 11.x        | 0.140 |
| news-naidheachdan                  | iOS 5 - Safari 5.x        | 0.140 |
| news-naidheachdan                  | Unspecified - Opera Mini 4.x        | 0.175 |
| news-naidheachdan                  | Windows 10 - IE 11.x        | 1.920 |
| news-naidheachdan                  | Windows 10 - Edge 15.x        | 0.209 |
| news-ws-afaanoromoo                  | Windows 10 - Edge 13.x        | 0.575 |
| news-ws-afaanoromoo                  | Android - Opera Mini 27.x        | 0.062 |
| news-ws-afaanoromoo                  | Java - Opera Mini 6.x        | 0.655 |
| news-ws-afaanoromoo                  | Android - Opera Mini 32.x        | 0.681 |
| news-ws-afaanoromoo                  | Android - Opera Mini 13.x        | 0.071 |
| news-ws-afaanoromoo                  | Android - Opera Mini 36.x        | 0.717 |
| news-ws-afaanoromoo                  | Android - Opera Mini 28.x        | 0.080 |
| news-ws-afaanoromoo                  | Android - Opera Mini 20.x        | 0.080 |
| news-ws-afaanoromoo                  | Android - Opera Mini 7.x        | 8.335 |
| news-ws-afaanoromoo                  | Android 2 - Android Browser 2.x        | 0.088 |
| news-ws-afaanoromoo                  | Windows 7 - IE 9.x        | 0.088 |
| news-ws-afaanoromoo                  | Android - Opera Mini 16.x        | 0.097 |
| news-ws-afaanoromoo                  | Windows 10 - Edge 14.x        | 0.106 |
| news-ws-afaanoromoo                  | Android - Opera Mini 37.x        | 0.115 |
| news-ws-afaanoromoo                  | Windows 10 - Edge 15.x        | 0.133 |
| news-ws-afaanoromoo                  | Android 4 - Android Browser 4.x        | 1.363 |
| news-ws-afaanoromoo                  | Windows 7 - IE 11.x        | 1.398 |
| news-ws-afaanoromoo                  | Android - Opera Mini 15.x        | 0.142 |
| news-ws-afaanoromoo                  | Windows 8 - IE 11.x        | 0.150 |
| news-ws-afaanoromoo                  | Windows 10 - IE 11.x        | 0.168 |
| news-ws-afaanoromoo                  | Java - Opera Mini 8.x        | 0.221 |
| news-ws-afaanoromoo                  | VRE - Opera Mini 4.x        | 0.230 |
| news-ws-afaanoromoo                  | Windows 10 - Edge 12.x        | 0.283 |
| news-ws-afaanoromoo                  | Android - Opera Mini 35.x        | 0.398 |
| news-ws-afaanoromoo                  | Java - Opera Mini 4.x        | 4.592 |
| news-ws-afaanoromoo                  | Unspecified - Opera Mini 4.x        | 4.734 |
| news-ws-afaanoromoo                  | Android - Opera Mini 12.x        | 0.053 |
| news-ws-afaanoromoo                  | Windows 8 - IE 10.x        | 0.053 |
| news-ws-afaanoromoo                  | Android - Opera Mini 33.x        | 0.531 |
| news-ws-afrique                  | Android - Opera Mini 33.x        | 0.202 |
| news-ws-afrique                  | Android - Opera Mini 26.x        | 0.205 |
| news-ws-afrique                  | Java - Opera Mini 4.x        | 2.066 |
| news-ws-afrique                  | Windows 8 - IE 11.x        | 0.214 |
| news-ws-afrique                  | Java - Opera Mini 6.x        | 0.229 |
| news-ws-afrique                  | Android - Opera Mini 16.x        | 0.259 |
| news-ws-afrique                  | Android - Opera Mini 12.x        | 0.302 |
| news-ws-afrique                  | Windows 10 - IE 11.x        | 0.311 |
| news-ws-afrique                  | Android - Opera Mini 32.x        | 0.350 |
| news-ws-afrique                  | Android - Opera Mini 35.x        | 0.377 |
| news-ws-afrique                  | Windows Phone 8 - IE 10.x        | 0.051 |
| news-ws-afrique                  | Android - Opera Mini 8.x        | 0.054 |
| news-ws-afrique                  | Android - Opera Mini 31.x        | 0.057 |
| news-ws-afrique                  | Android - Opera Mini 36.x        | 0.675 |
| news-ws-afrique                  | Android - Opera Mini 18.x        | 0.075 |
| news-ws-afrique                  | Windows 7 - IE 11.x        | 0.763 |
| news-ws-afrique                  | Android - Opera Mini 23.x        | 0.084 |
| news-ws-afrique                  | Android - Opera Mini 11.x        | 0.087 |
| news-ws-afrique                  | Android - Opera Mini 9.x        | 0.093 |
| news-ws-afrique                  | VRE - Opera Mini 4.x        | 0.093 |
| news-ws-afrique                  | Android - Opera Mini 37.x        | 0.103 |
| news-ws-afrique                  | Android - Opera Mini 27.x        | 0.103 |
| news-ws-afrique                  | Android 4 - Android Browser 4.x        | 1.074 |
| news-ws-afrique                  | Java - Opera Mini 8.x        | 0.115 |
| news-ws-afrique                  | Android - Opera Mini 7.x        | 1.257 |
| news-ws-afrique                  | Android - Opera Mini 15.x        | 0.133 |
| news-ws-afrique                  | Windows Phone 8 - IE 11.x        | 0.142 |
| news-ws-afrique                  | Android - Opera Mini 24.x        | 0.169 |
| news-ws-afrique                  | Android 2 - Android Browser 2.x        | 0.175 |
| news-ws-afrique                  | Android - Opera Mini 28.x        | 0.175 |
| news-ws-afrique                  | Android - Opera Mini 20.x        | 0.184 |
| news-ws-afrique                  | Android - Opera Mini 30.x        | 0.184 |
| news-ws-afrique                  | Unspecified - Opera Mini 4.x        | 18.467 |
| news-ws-amharic                  | Windows 10 - IE 11.x        | 0.394 |
| news-ws-amharic                  | Windows 10 - Edge 13.x        | 0.414 |
| news-ws-amharic                  | Android - Opera Mini 34.x        | 0.052 |
| news-ws-amharic                  | Android - Opera Mini 16.x        | 0.057 |
| news-ws-amharic                  | Android - Opera Mini 13.x        | 0.057 |
| news-ws-amharic                  | Android - Opera Mini 28.x        | 0.057 |
| news-ws-amharic                  | Windows 8 - IE 10.x        | 0.057 |
| news-ws-amharic                  | Android - Opera Mini 35.x        | 0.580 |
| news-ws-amharic                  | Windows Phone 8 - IE 11.x        | 0.062 |
| news-ws-amharic                  | iOS 7 - Safari 7.x        | 0.062 |
| news-ws-amharic                  | Android - Opera Mini 33.x        | 0.622 |
| news-ws-amharic                  | Android - Opera Mini 7.x        | 6.549 |
| news-ws-amharic                  | Windows 7 - IE 9.x        | 0.067 |
| news-ws-amharic                  | Android - Opera Mini 27.x        | 0.073 |
| news-ws-amharic                  | Android - Opera Mini 12.x        | 0.073 |
| news-ws-amharic                  | Android - Opera Mini 32.x        | 0.798 |
| news-ws-amharic                  | Unspecified - Opera Mini 4.x        | 0.922 |
| news-ws-amharic                  | Android - Opera Mini 20.x        | 0.093 |
| news-ws-amharic                  | VRE - Opera Mini 4.x        | 0.093 |
| news-ws-amharic                  | Windows 10 - Edge 14.x        | 0.098 |
| news-ws-amharic                  | Java - Opera Mini 4.x        | 1.098 |
| news-ws-amharic                  | Android - Opera Mini 36.x        | 1.140 |
| news-ws-amharic                  | Android 4 - Android Browser 4.x        | 1.243 |
| news-ws-amharic                  | Windows 7 - IE 11.x        | 1.394 |
| news-ws-amharic                  | Windows 10 - Edge 15.x        | 0.140 |
| news-ws-amharic                  | Android - Opera Mini 15.x        | 0.145 |
| news-ws-amharic                  | Windows 8 - IE 11.x        | 0.150 |
| news-ws-amharic                  | Windows 10 - Edge 12.x        | 0.192 |
| news-ws-amharic                  | Java - Opera Mini 8.x        | 0.212 |
| news-ws-amharic                  | Android - Opera Mini 37.x        | 0.218 |
| news-ws-amharic                  | Java - Opera Mini 6.x        | 0.290 |
| news-ws-arabic                  | Java - Opera Mini 4.x        | 0.310 |
| news-ws-arabic                  | Windows 10 - IE 11.x        | 0.388 |
| news-ws-arabic                  | Android - Opera Mini 36.x        | 0.445 |
| news-ws-arabic                  | Android - Opera Mini 7.x        | 0.466 |
| news-ws-arabic                  | Android 2 - Android Browser 2.x        | 0.054 |
| news-ws-arabic                  | Windows 7 - IE 11.x        | 0.717 |
| news-ws-arabic                  | Windows Phone 8 - IE 11.x        | 0.073 |
| news-ws-arabic                  | iOS 7 - Safari 7.x        | 0.127 |
| news-ws-arabic                  | Android 4 - Android Browser 4.x        | 1.332 |
| news-ws-arabic                  | Android - Opera Mini 37.x        | 0.136 |
| news-ws-arabic                  | Windows 8 - IE 11.x        | 0.164 |
| news-ws-azeri                  | Android - Opera Mini 36.x        | 0.489 |
| news-ws-azeri                  | Android - Opera Mini 33.x        | 0.050 |
| news-ws-azeri                  | Android - Opera Mini 37.x        | 0.071 |
| news-ws-azeri                  | Android - Opera Mini 35.x        | 0.078 |
| news-ws-azeri                  | Windows 10 - IE 11.x        | 0.085 |
| news-ws-azeri                  | iOS 7 - Safari 7.x        | 0.085 |
| news-ws-azeri                  | Android 2 - Android Browser 2.x        | 0.099 |
| news-ws-azeri                  | Windows Phone 8 - IE 11.x        | 0.099 |
| news-ws-azeri                  | Android - Opera Mini 20.x        | 0.106 |
| news-ws-azeri                  | Android 4 - Android Browser 4.x        | 1.253 |
| news-ws-azeri                  | Android - Opera Mini 7.x        | 0.142 |
| news-ws-azeri                  | Java - Opera Mini 8.x        | 0.149 |
| news-ws-azeri                  | Windows 7 - IE 11.x        | 0.156 |
| news-ws-azeri                  | Java - Opera Mini 4.x        | 0.404 |
| news-ws-bengali                  | Android - Opera Mini 30.x        | 0.058 |
| news-ws-bengali                  | Android - Opera Mini 21.x        | 0.061 |
| news-ws-bengali                  | Android - Opera Mini 20.x        | 0.067 |
| news-ws-bengali                  | Android - Opera Mini 14.x        | 0.069 |
| news-ws-bengali                  | Windows 7 - IE 11.x        | 0.079 |
| news-ws-bengali                  | Android - Opera Mini 10.x        | 0.082 |
| news-ws-bengali                  | Windows Phone 10 - Edge 14.x        | 0.085 |
| news-ws-bengali                  | Android 4 - Android Browser 4.x        | 0.865 |
| news-ws-bengali                  | Android - Opera Mini 18.x        | 0.089 |
| news-ws-bengali                  | Java - Opera Mini 8.x        | 0.090 |
| news-ws-bengali                  | Android - Opera Mini 7.x        | 1.029 |
| news-ws-bengali                  | Android - Opera Mini 33.x        | 0.119 |
| news-ws-bengali                  | Android - Opera Mini 36.x        | 1.203 |
| news-ws-bengali                  | Windows Phone 8 - IE 11.x        | 0.127 |
| news-ws-bengali                  | Android - Opera Mini 28.x        | 0.137 |
| news-ws-bengali                  | Android - Opera Mini 32.x        | 0.142 |
| news-ws-bengali                  | Unspecified - Opera Mini 4.x        | 1.784 |
| news-ws-bengali                  | Android - Opera Mini 37.x        | 0.195 |
| news-ws-bengali                  | Android - Opera Mini 15.x        | 0.209 |
| news-ws-bengali                  | Java - Opera Mini 4.x        | 2.162 |
| news-ws-bengali                  | Android - Opera Mini 35.x        | 0.373 |
| news-ws-burmese                  | Windows 7 - IE 11.x        | 0.166 |
| news-ws-burmese                  | Android 4 - Android Browser 4.x        | 3.217 |
| news-ws-burmese                  | Windows 8 - IE 11.x        | 0.081 |
| news-ws-gahuza                  | Android - Opera Mini 16.x        | 1.080 |
| news-ws-gahuza                  | Unspecified - Opera Mini 4.x        | 11.351 |
| news-ws-gahuza                  | Java - Opera Mini 8.x        | 0.122 |
| news-ws-gahuza                  | Windows Phone 8 - IE 11.x        | 0.122 |
| news-ws-gahuza                  | Android - Opera Mini 9.x        | 0.152 |
| news-ws-gahuza                  | Android - Opera Mini 37.x        | 0.152 |
| news-ws-gahuza                  | Android - Opera Mini 23.x        | 0.152 |
| news-ws-gahuza                  | Windows 10 - Edge 13.x        | 0.152 |
| news-ws-gahuza                  | Android - Opera Mini 36.x        | 1.613 |
| news-ws-gahuza                  | Android - Opera Mini 26.x        | 0.167 |
| news-ws-gahuza                  | Android - Opera Mini 24.x        | 0.198 |
| news-ws-gahuza                  | Android - Opera Mini 28.x        | 0.228 |
| news-ws-gahuza                  | Android - Opera Mini 30.x        | 0.259 |
| news-ws-gahuza                  | Android - Opera Mini 11.x        | 0.259 |
| news-ws-gahuza                  | Windows 10 - IE 11.x        | 0.289 |
| news-ws-gahuza                  | Android - Opera Mini 20.x        | 0.304 |
| news-ws-gahuza                  | VRE - Opera Mini 4.x        | 0.335 |
| news-ws-gahuza                  | Windows 8 - IE 11.x        | 0.335 |
| news-ws-gahuza                  | Android - Opera Mini 7.x        | 4.169 |
| news-ws-gahuza                  | Android - Opera Mini 33.x        | 0.441 |
| news-ws-gahuza                  | Android - Opera Mini 32.x        | 0.472 |
| news-ws-gahuza                  | Android - Opera Mini 15.x        | 0.487 |
| news-ws-gahuza                  | Android 4 - Android Browser 4.x        | 0.593 |
| news-ws-gahuza                  | Android - Opera Mini 22.x        | 0.061 |
| news-ws-gahuza                  | Android - Opera Mini 6.x        | 0.061 |
| news-ws-gahuza                  | Android - Opera Mini 35.x        | 0.624 |
| news-ws-gahuza                  | Android - Opera Mini 12.x        | 0.639 |
| news-ws-gahuza                  | Windows 7 - IE 11.x        | 0.685 |
| news-ws-gahuza                  | Java - Opera Mini 4.x        | 7.091 |
| news-ws-gahuza                  | Android - Opera Mini 19.x        | 0.076 |
| news-ws-gahuza                  | Android - Opera Mini 27.x        | 0.076 |
| news-ws-gahuza                  | Java - Opera Mini 6.x        | 0.776 |
| news-ws-gahuza                  | Android - Opera Mini 14.x        | 0.091 |
| news-ws-gahuza                  | iOS 7 - Safari 7.x        | 0.091 |
| news-ws-gujarati                  | Android 4 - Android Browser 4.x        | 0.204 |
| news-ws-hausa                  | Android - Opera Mini 9.x        | 0.358 |
| news-ws-hausa                  | Java - Opera Mini 7.x        | 0.389 |
| news-ws-hausa                  | Java - Opera Mini 4.x        | 41.471 |
| news-ws-hausa                  | Java - Opera Mini 6.x        | 4.235 |
| news-ws-hausa                  | Android 4 - Android Browser 4.x        | 0.426 |
| news-ws-hausa                  | Android - Opera Mini 28.x        | 0.546 |
| news-ws-hausa                  | Android - Opera Mini 11.x        | 0.561 |
| news-ws-hausa                  | Android - Opera Mini 23.x        | 0.578 |
| news-ws-hausa                  | Java - Opera Mini 8.x        | 0.583 |
| news-ws-hausa                  | Android - Opera Mini 25.x        | 0.059 |
| news-ws-hausa                  | Android - Opera Mini 20.x        | 0.596 |
| news-ws-hausa                  | Android - Opera Mini 32.x        | 0.604 |
| news-ws-hausa                  | Android - Opera Mini 7.x        | 6.156 |
| news-ws-hausa                  | Android - Opera Mini 26.x        | 0.616 |
| news-ws-hausa                  | Android - Opera Mini 35.x        | 0.653 |
| news-ws-hausa                  | Android - Opera Mini 14.x        | 0.066 |
| news-ws-hausa                  | Android - Opera Mini 18.x        | 0.072 |
| news-ws-hausa                  | Android - Opera Mini 30.x        | 0.743 |
| news-ws-hausa                  | Android - Opera Mini 24.x        | 0.758 |
| news-ws-hausa                  | VRE - Opera Mini 4.x        | 0.758 |
| news-ws-hausa                  | Windows Phone 8 - IE 11.x        | 0.078 |
| news-ws-hausa                  | Symbian - Opera Mini 7.x        | 0.079 |
| news-ws-hausa                  | Android - Opera Mini 12.x        | 0.827 |
| news-ws-hausa                  | Android - Opera Mini 21.x        | 0.083 |
| news-ws-hausa                  | Java - Opera Mini 5.x        | 0.094 |
| news-ws-hausa                  | Android - Opera Mini 27.x        | 0.968 |
| news-ws-hausa                  | Android - Opera Mini 36.x        | 1.005 |
| news-ws-hausa                  | Android - Opera Mini 15.x        | 1.016 |
| news-ws-hausa                  | Android - Opera Mini 29.x        | 0.123 |
| news-ws-hausa                  | Android - Opera Mini 16.x        | 1.312 |
| news-ws-hausa                  | Unspecified - Opera Mini 4.x        | 13.207 |
| news-ws-hausa                  | Android - Opera Mini 19.x        | 0.156 |
| news-ws-hausa                  | Android - Opera Mini 31.x        | 0.159 |
| news-ws-hausa                  | Android - Opera Mini 37.x        | 0.169 |
| news-ws-hausa                  | Android - Opera Mini 33.x        | 0.269 |
| news-ws-hindi                  | Windows 7 - IE 11.x        | 0.210 |
| news-ws-hindi                  | Android - Opera Mini 36.x        | 0.301 |
| news-ws-hindi                  | Java - Opera Mini 8.x        | 0.363 |
| news-ws-hindi                  | Android 4 - Android Browser 4.x        | 0.457 |
| news-ws-hindi                  | Java - Opera Mini 7.x        | 0.055 |
| news-ws-hindi                  | Windows 8 - IE 11.x        | 0.055 |
| news-ws-hindi                  | Windows Phone 8 - IE 11.x        | 0.089 |
| news-ws-hindi                  | Android - Opera Mini 35.x        | 0.090 |
| news-ws-hindi                  | Java - Opera Mini 4.x        | 0.997 |
| news-ws-hindi                  | Windows 10 - IE 11.x        | 0.100 |
| news-ws-hindi                  | Android - Opera Mini 7.x        | 0.136 |
| news-ws-igbo                  | Android 4 - Android Browser 4.x        | 1.279 |
| news-ws-igbo                  | Android - Opera Mini 15.x        | 0.146 |
| news-ws-igbo                  | Android - Opera Mini 24.x        | 0.146 |
| news-ws-igbo                  | Android - Opera Mini 33.x        | 0.146 |
| news-ws-igbo                  | Android - Opera Mini 27.x        | 0.164 |
| news-ws-igbo                  | Android - Opera Mini 7.x        | 1.736 |
| news-ws-igbo                  | Android - Opera Mini 20.x        | 0.183 |
| news-ws-igbo                  | Windows Phone 8 - IE 11.x        | 0.219 |
| news-ws-igbo                  | Android - Opera Mini 35.x        | 0.238 |
| news-ws-igbo                  | Android - Opera Mini 26.x        | 0.238 |
| news-ws-igbo                  | Android - Opera Mini 32.x        | 0.311 |
| news-ws-igbo                  | Unspecified - Opera Mini 4.x        | 0.329 |
| news-ws-igbo                  | Android - Opera Mini 16.x        | 0.384 |
| news-ws-igbo                  | Android - Opera Mini 12.x        | 0.384 |
| news-ws-igbo                  | Android - Opera Mini 36.x        | 0.439 |
| news-ws-igbo                  | Android - Opera Mini 21.x        | 0.055 |
| news-ws-igbo                  | Android - Opera Mini 17.x        | 0.055 |
| news-ws-igbo                  | Android - Opera Mini 28.x        | 0.055 |
| news-ws-igbo                  | Android - Opera Mini 30.x        | 0.055 |
| news-ws-igbo                  | Android - Opera Mini 29.x        | 0.055 |
| news-ws-igbo                  | BlackBerry OS Touch - BlackBerry Browser 10.x        | 0.055 |
| news-ws-igbo                  | Java - Opera Mini 8.x        | 0.055 |
| news-ws-igbo                  | Java - Opera Mini 4.x        | 0.548 |
| news-ws-igbo                  | Android 2 - Android Browser 2.x        | 0.073 |
| news-ws-igbo                  | BlackBerry OS 10 - BlackBerry Browser 10.x        | 0.073 |
| news-ws-igbo                  | Android - Opera Mini 9.x        | 0.091 |
| news-ws-igbo                  | Android - Opera Mini 19.x        | 0.091 |
| news-ws-igbo                  | Android - Opera Mini 23.x        | 0.091 |
| news-ws-igbo                  | Java - Opera Mini 6.x        | 0.091 |
| news-ws-igbo                  | Windows 7 - IE 11.x        | 0.091 |
| news-ws-igbo                  | iOS 7 - Safari 7.x        | 0.091 |
| news-ws-igbo                  | Android - Opera Mini 11.x        | 0.110 |
| news-ws-indonesia                  | Android - Opera Mini 7.x        | 0.465 |
| news-ws-indonesia                  | Java - Opera Mini 7.x        | 0.053 |
| news-ws-indonesia                  | Android 2 - Android Browser 2.x        | 0.056 |
| news-ws-indonesia                  | Windows 10 - IE 11.x        | 0.057 |
| news-ws-indonesia                  | iOS 7 - Safari 7.x        | 0.069 |
| news-ws-indonesia                  | Android - Opera Mini 18.x        | 0.070 |
| news-ws-indonesia                  | Windows Phone 8 - IE 11.x        | 0.071 |
| news-ws-indonesia                  | Android - Opera Mini 37.x        | 0.081 |
| news-ws-indonesia                  | Android - Opera Mini 36.x        | 0.811 |
| news-ws-indonesia                  | Java - Opera Mini 8.x        | 0.083 |
| news-ws-indonesia                  | Android 4 - Android Browser 4.x        | 0.930 |
| news-ws-indonesia                  | Android - Opera Mini 33.x        | 0.108 |
| news-ws-indonesia                  | Android - Opera Mini 32.x        | 0.116 |
| news-ws-indonesia                  | Java - Opera Mini 4.x        | 1.208 |
| news-ws-indonesia                  | Windows 7 - IE 11.x        | 0.127 |
| news-ws-indonesia                  | Android - Opera Mini 20.x        | 0.137 |
| news-ws-indonesia                  | Android - Opera Mini 10.x        | 0.163 |
| news-ws-indonesia                  | Android - Opera Mini 35.x        | 0.302 |
| news-ws-korean                  | Windows 10 - IE 11.x        | 2.647 |
| news-ws-korean                  | Windows 7 - IE 11.x        | 2.715 |
| news-ws-korean                  | Windows 8 - IE 11.x        | 0.369 |
| news-ws-korean                  | Windows 7 - IE 9.x        | 0.083 |
| news-ws-korean                  | Windows 7 - IE 10.x        | 0.113 |
| news-ws-korean                  | Android 4 - Android Browser 4.x        | 0.218 |
| news-ws-kyrgyz                  | Java - Opera Mini 8.x        | 0.194 |
| news-ws-kyrgyz                  | Windows 7 - IE 11.x        | 0.218 |
| news-ws-kyrgyz                  | Android - Opera Mini 7.x        | 0.315 |
| news-ws-kyrgyz                  | Java - Opera Mini 4.x        | 0.388 |
| news-ws-kyrgyz                  | VRE - Opera Mini 4.x        | 0.073 |
| news-ws-kyrgyz                  | iOS 7 - Safari 7.x        | 0.073 |
| news-ws-kyrgyz                  | Windows 10 - IE 11.x        | 0.097 |
| news-ws-kyrgyz                  | Android 4 - Android Browser 4.x        | 1.139 |
| news-ws-kyrgyz                  | Android - Opera Mini 20.x        | 0.121 |
| news-ws-kyrgyz                  | Android - Opera Mini 36.x        | 0.145 |
| news-ws-marathi                  | Java - Opera Mini 8.x        | 0.144 |
| news-ws-marathi                  | Android - Opera Mini 36.x        | 0.173 |
| news-ws-marathi                  | Java - Opera Mini 4.x        | 0.215 |
| news-ws-marathi                  | Android 4 - Android Browser 4.x        | 0.303 |
| news-ws-marathi                  | Windows Phone 8 - IE 11.x        | 0.057 |
| news-ws-marathi                  | Android - Opera Mini 7.x        | 0.069 |
| news-ws-marathi                  | Windows 10 - IE 11.x        | 0.069 |
| news-ws-marathi                  | Windows 7 - IE 11.x        | 0.112 |
| news-ws-mundo                  | iOS 7 - Safari 7.x        | 0.068 |
| news-ws-mundo                  | Windows 8 - IE 11.x        | 0.144 |
| news-ws-mundo                  | Windows Phone 8 - IE 11.x        | 0.154 |
| news-ws-mundo                  | Windows 10 - IE 11.x        | 0.274 |
| news-ws-mundo                  | Android 4 - Android Browser 4.x        | 0.440 |
| news-ws-mundo                  | Windows 7 - IE 11.x        | 0.491 |
| news-ws-nepali                  | Android - Opera Mini 7.x        | 0.229 |
| news-ws-nepali                  | Android - Opera Mini 36.x        | 0.422 |
| news-ws-nepali                  | Windows 10 - IE 11.x        | 0.050 |
| news-ws-nepali                  | Android - Opera Mini 32.x        | 0.052 |
| news-ws-nepali                  | Java - Opera Mini 4.x        | 0.079 |
| news-ws-nepali                  | Android - Opera Mini 35.x        | 0.096 |
| news-ws-nepali                  | Android 4 - Android Browser 4.x        | 1.020 |
| news-ws-nepali                  | Windows 7 - IE 11.x        | 0.102 |
| news-ws-pashto                  | Unspecified - Opera Mini 4.x        | 0.066 |
| news-ws-pashto                  | Windows Phone 8 - IE 11.x        | 0.066 |
| news-ws-pashto                  | Java - Opera Mini 4.x        | 0.908 |
| news-ws-pashto                  | Android 2 - Android Browser 2.x        | 0.116 |
| news-ws-pashto                  | Windows 10 - Edge 15.x        | 0.124 |
| news-ws-pashto                  | Windows 7 - IE 11.x        | 1.271 |
| news-ws-pashto                  | Android 4 - Android Browser 4.x        | 1.511 |
| news-ws-pashto                  | iOS 7 - Safari 7.x        | 0.165 |
| news-ws-pashto                  | Android - Opera Mini 7.x        | 0.198 |
| news-ws-pashto                  | Android - Opera Mini 36.x        | 0.264 |
| news-ws-pashto                  | Windows 8 - IE 11.x        | 0.305 |
| news-ws-pashto                  | Windows 10 - IE 11.x        | 0.363 |
| news-ws-pashto                  | Android - Opera Mini 18.x        | 0.050 |
| news-ws-pashto                  | Windows 10 - Edge 14.x        | 0.050 |
| news-ws-pashto                  | Windows 10 - Edge 12.x        | 0.050 |
| news-ws-persian                  | Java - Opera Mini 4.x        | 0.296 |
| news-ws-persian                  | Windows 8 - IE 11.x        | 0.352 |
| news-ws-persian                  | Windows 10 - IE 11.x        | 0.413 |
| news-ws-persian                  | Android - Opera Mini 26.x        | 0.050 |
| news-ws-persian                  | Windows 7 - IE 10.x        | 0.052 |
| news-ws-persian                  | Windows 10 - Edge 14.x        | 0.055 |
| news-ws-persian                  | Windows 10 - Edge 15.x        | 0.056 |
| news-ws-persian                  | Windows 7 - IE 9.x        | 0.060 |
| news-ws-persian                  | Android - Opera Mini 7.x        | 0.102 |
| news-ws-persian                  | iOS 7 - Safari 7.x        | 0.104 |
| news-ws-persian                  | Android 4 - Android Browser 4.x        | 1.041 |
| news-ws-persian                  | Windows 7 - IE 11.x        | 1.329 |
| news-ws-pidgin                  | Android - Opera Mini 36.x        | 0.483 |
| news-ws-pidgin                  | BlackBerry OS 10 - BlackBerry Browser 10.x        | 0.053 |
| news-ws-pidgin                  | Android - Opera Mini 11.x        | 0.059 |
| news-ws-pidgin                  | Android - Opera Mini 31.x        | 0.065 |
| news-ws-pidgin                  | Java - Opera Mini 8.x        | 0.065 |
| news-ws-pidgin                  | Android - Opera Mini 7.x        | 0.789 |
| news-ws-pidgin                  | Android - Opera Mini 24.x        | 0.082 |
| news-ws-pidgin                  | Android - Opera Mini 23.x        | 0.088 |
| news-ws-pidgin                  | Android - Opera Mini 26.x        | 0.088 |
| news-ws-pidgin                  | Unspecified - Opera Mini 4.x        | 0.912 |
| news-ws-pidgin                  | Java - Opera Mini 6.x        | 0.100 |
| news-ws-pidgin                  | Java - Opera Mini 4.x        | 1.030 |
| news-ws-pidgin                  | Android - Opera Mini 32.x        | 0.106 |
| news-ws-pidgin                  | Android - Opera Mini 20.x        | 0.106 |
| news-ws-pidgin                  | Android - Opera Mini 28.x        | 0.129 |
| news-ws-pidgin                  | Android - Opera Mini 30.x        | 0.129 |
| news-ws-pidgin                  | Android - Opera Mini 12.x        | 0.129 |
| news-ws-pidgin                  | Windows Phone 8 - IE 11.x        | 0.129 |
| news-ws-pidgin                  | Android - Opera Mini 33.x        | 0.135 |
| news-ws-pidgin                  | Android - Opera Mini 15.x        | 0.141 |
| news-ws-pidgin                  | Android - Opera Mini 27.x        | 0.153 |
| news-ws-pidgin                  | Android - Opera Mini 16.x        | 0.159 |
| news-ws-pidgin                  | Windows 10 - IE 11.x        | 0.159 |
| news-ws-pidgin                  | Android - Opera Mini 35.x        | 0.230 |
| news-ws-pidgin                  | Windows 7 - IE 11.x        | 0.324 |
| news-ws-pidgin                  | Android 4 - Android Browser 4.x        | 0.335 |
| news-ws-portuguese                  | Windows 8 - IE 11.x        | 0.151 |
| news-ws-portuguese                  | Windows 10 - IE 11.x        | 0.179 |
| news-ws-portuguese                  | Windows Phone 8 - IE 11.x        | 0.287 |
| news-ws-portuguese                  | Windows 7 - IE 11.x        | 0.379 |
| news-ws-portuguese                  | Android 4 - Android Browser 4.x        | 0.465 |
| news-ws-portuguese                  | Windows Phone 10 - Edge 14.x        | 0.052 |
| news-ws-portuguese                  | iOS 7 - Safari 7.x        | 0.067 |
| news-ws-portuguese                  | Windows Phone 10 - Edge 15.x        | 0.073 |
| news-ws-punjabi                  | Android 4 - Android Browser 4.x        | 0.367 |
| news-ws-punjabi                  | Android - Opera Mini 36.x        | 0.058 |
| news-ws-punjabi                  | Java - Opera Mini 4.x        | 0.062 |
| news-ws-russian                  | Windows Phone 8 - IE 11.x        | 0.203 |
| news-ws-russian                  | Windows 8 - IE 11.x        | 0.258 |
| news-ws-russian                  | Windows 10 - IE 11.x        | 0.342 |
| news-ws-russian                  | Android - Opera Mini 7.x        | 0.050 |
| news-ws-russian                  | Android 4 - Android Browser 4.x        | 0.508 |
| news-ws-russian                  | Windows Phone 10 - Edge 15.x        | 0.067 |
| news-ws-russian                  | Java - Opera Mini 4.x        | 0.078 |
| news-ws-russian                  | iOS 7 - Safari 7.x        | 0.129 |
| news-ws-russian                  | Windows 7 - IE 11.x        | 1.311 |
| news-ws-serbian                  | Windows Phone 10 - Edge 15.x        | 0.057 |
| news-ws-serbian                  | Android 4 - Android Browser 4.x        | 0.672 |
| news-ws-serbian                  | Windows Phone 8 - IE 11.x        | 0.097 |
| news-ws-serbian                  | Windows 10 - IE 11.x        | 0.105 |
| news-ws-serbian                  | Windows 7 - IE 11.x        | 0.308 |
| news-ws-sinhala                  | Windows Phone 10 - Edge 15.x        | 0.053 |
| news-ws-sinhala                  | Android 4 - Android Browser 4.x        | 0.539 |
| news-ws-sinhala                  | Unspecified - Opera Mini 4.x        | 0.060 |
| news-ws-sinhala                  | Windows Phone 10 - Edge 14.x        | 0.067 |
| news-ws-sinhala                  | Windows 7 - IE 11.x        | 0.759 |
| news-ws-sinhala                  | Java - Opera Mini 4.x        | 0.087 |
| news-ws-sinhala                  | iOS 7 - Safari 7.x        | 0.087 |
| news-ws-sinhala                  | Android - Opera Mini 36.x        | 0.093 |
| news-ws-sinhala                  | Windows 10 - IE 11.x        | 0.273 |
| news-ws-sinhala                  | Windows Phone 8 - IE 11.x        | 0.373 |
| news-ws-sinhala                  | Windows 8 - IE 11.x        | 0.399 |
| news-ws-somali                  | Android - Opera Mini 15.x        | 0.180 |
| news-ws-somali                  | Android - Opera Mini 37.x        | 0.180 |
| news-ws-somali                  | Java - Opera Mini 8.x        | 0.180 |
| news-ws-somali                  | Android - Opera Mini 7.x        | 1.821 |
| news-ws-somali                  | Windows 10 - IE 11.x        | 0.182 |
| news-ws-somali                  | Unspecified - Opera Mini 4.x        | 0.270 |
| news-ws-somali                  | Android - Opera Mini 35.x        | 0.318 |
| news-ws-somali                  | Android - Opera Mini 16.x        | 0.318 |
| news-ws-somali                  | Windows 7 - IE 11.x        | 0.360 |
| news-ws-somali                  | Windows Phone 8 - IE 11.x        | 0.054 |
| news-ws-somali                  | Android - Opera Mini 28.x        | 0.056 |
| news-ws-somali                  | Windows 10 - Edge 15.x        | 0.056 |
| news-ws-somali                  | Android - Opera Mini 24.x        | 0.059 |
| news-ws-somali                  | Android 4 - Android Browser 4.x        | 0.657 |
| news-ws-somali                  | Android - Opera Mini 11.x        | 0.067 |
| news-ws-somali                  | Android - Opera Mini 30.x        | 0.069 |
| news-ws-somali                  | Android - Opera Mini 23.x        | 0.074 |
| news-ws-somali                  | Windows 8 - IE 11.x        | 0.090 |
| news-ws-somali                  | Java - Opera Mini 4.x        | 0.927 |
| news-ws-somali                  | iOS 7 - Safari 7.x        | 0.095 |
| news-ws-somali                  | Android - Opera Mini 36.x        | 1.014 |
| news-ws-somali                  | Android 2 - Android Browser 2.x        | 0.110 |
| news-ws-somali                  | Android - Opera Mini 20.x        | 0.113 |
| news-ws-somali                  | Android - Opera Mini 33.x        | 0.118 |
| news-ws-somali                  | Android - Opera Mini 27.x        | 0.123 |
| news-ws-somali                  | Android - Opera Mini 32.x        | 0.144 |
| news-ws-somali                  | Android - Opera Mini 12.x        | 0.144 |
| news-ws-swahili                  | Android - Opera Mini 24.x        | 0.125 |
| news-ws-swahili                  | Android 4 - Android Browser 4.x        | 1.394 |
| news-ws-swahili                  | Android - Opera Mini 27.x        | 0.147 |
| news-ws-swahili                  | Android - Opera Mini 6.x        | 0.149 |
| news-ws-swahili                  | Android 2 - Android Browser 2.x        | 0.163 |
| news-ws-swahili                  | Windows Phone 8 - IE 11.x        | 0.163 |
| news-ws-swahili                  | Java - Opera Mini 8.x        | 0.165 |
| news-ws-swahili                  | Android - Opera Mini 26.x        | 0.177 |
| news-ws-swahili                  | Windows 7 - IE 11.x        | 0.181 |
| news-ws-swahili                  | Android - Opera Mini 28.x        | 0.227 |
| news-ws-swahili                  | Android - Opera Mini 30.x        | 0.231 |
| news-ws-swahili                  | Android - Opera Mini 36.x        | 2.532 |
| news-ws-swahili                  | Android - Opera Mini 7.x        | 2.569 |
| news-ws-swahili                  | Android - Opera Mini 20.x        | 0.305 |
| news-ws-swahili                  | Java - Opera Mini 6.x        | 3.079 |
| news-ws-swahili                  | Android - Opera Mini 11.x        | 0.339 |
| news-ws-swahili                  | VRE - Opera Mini 4.x        | 0.343 |
| news-ws-swahili                  | Android - Opera Mini 33.x        | 0.408 |
| news-ws-swahili                  | Android - Opera Mini 37.x        | 0.424 |
| news-ws-swahili                  | Android - Opera Mini 16.x        | 0.502 |
| news-ws-swahili                  | Android - Opera Mini 32.x        | 0.526 |
| news-ws-swahili                  | Windows Phone 8 - IE 10.x        | 0.056 |
| news-ws-swahili                  | Android - Opera Mini 12.x        | 0.586 |
| news-ws-swahili                  | Android - Opera Mini 15.x        | 0.596 |
| news-ws-swahili                  | Windows 10 - IE 11.x        | 0.060 |
| news-ws-swahili                  | Android - Opera Mini 29.x        | 0.062 |
| news-ws-swahili                  | iOS 7 - Safari 7.x        | 0.066 |
| news-ws-swahili                  | Android - Opera Mini 5.x        | 0.078 |
| news-ws-swahili                  | Java - Opera Mini 4.x        | 7.882 |
| news-ws-swahili                  | Android - Opera Mini 31.x        | 0.092 |
| news-ws-swahili                  | Android - Opera Mini 23.x        | 0.108 |
| news-ws-swahili                  | Android - Opera Mini 9.x        | 0.110 |
| news-ws-swahili                  | Android - Opera Mini 35.x        | 1.167 |
| news-ws-swahili                  | Unspecified - Opera Mini 4.x        | 12.112 |
| news-ws-tamil                  | Android - Opera Mini 35.x        | 0.123 |
| news-ws-tamil                  | Windows 10 - IE 11.x        | 0.201 |
| news-ws-tamil                  | Java - Opera Mini 8.x        | 0.221 |
| news-ws-tamil                  | Windows 7 - IE 11.x        | 0.340 |
| news-ws-tamil                  | Android - Opera Mini 36.x        | 0.376 |
| news-ws-tamil                  | Android 4 - Android Browser 4.x        | 0.450 |
| news-ws-tamil                  | Java - Opera Mini 4.x        | 0.466 |
| news-ws-tamil                  | Windows 8 - IE 11.x        | 0.057 |
| news-ws-tamil                  | Android - Opera Mini 37.x        | 0.063 |
| news-ws-tamil                  | Android - Opera Mini 7.x        | 0.078 |
| news-ws-tamil                  | Windows Phone 8 - IE 11.x        | 0.086 |
| news-ws-telugu                  | Android 4 - Android Browser 4.x        | 0.155 |
| news-ws-telugu                  | Windows Phone 8 - IE 11.x        | 0.055 |
| news-ws-telugu                  | Windows 7 - IE 11.x        | 0.063 |
| news-ws-telugu                  | Java - Opera Mini 8.x        | 0.069 |
| news-ws-telugu                  | Android - Opera Mini 36.x        | 0.089 |
| news-ws-telugu                  | Java - Opera Mini 4.x        | 0.090 |
| news-ws-tigrinya                  | Windows 10 - Edge 13.x        | 0.578 |
| news-ws-tigrinya                  | Android - Opera Mini 33.x        | 0.077 |
| news-ws-tigrinya                  | Android - Opera Mini 20.x        | 0.077 |
| news-ws-tigrinya                  | Windows 7 - IE 9.x        | 0.077 |
| news-ws-tigrinya                  | Windows 10 - Edge 14.x        | 0.094 |
| news-ws-tigrinya                  | Android 4 - Android Browser 4.x        | 0.995 |
| news-ws-tigrinya                  | Android - Opera Mini 32.x        | 0.111 |
| news-ws-tigrinya                  | Android - Opera Mini 35.x        | 0.111 |
| news-ws-tigrinya                  | Unspecified - Opera Mini 4.x        | 0.111 |
| news-ws-tigrinya                  | Android - Opera Mini 15.x        | 0.128 |
| news-ws-tigrinya                  | Java - Opera Mini 4.x        | 0.128 |
| news-ws-tigrinya                  | Android - Opera Mini 7.x        | 1.547 |
| news-ws-tigrinya                  | Windows 10 - Edge 15.x        | 0.187 |
| news-ws-tigrinya                  | Windows 7 - IE 11.x        | 1.990 |
| news-ws-tigrinya                  | Android - Opera Mini 36.x        | 0.213 |
| news-ws-tigrinya                  | Windows 8 - IE 11.x        | 0.281 |
| news-ws-tigrinya                  | Windows 10 - Edge 12.x        | 0.323 |
| news-ws-tigrinya                  | Windows 10 - IE 11.x        | 0.425 |
| news-ws-tigrinya                  | Windows 7 - IE 10.x        | 0.051 |
| news-ws-tigrinya                  | Windows 8 - IE 10.x        | 0.051 |
| news-ws-turkce                  | Windows 7 - IE 11.x        | 0.548 |
| news-ws-turkce                  | Android 4 - Android Browser 4.x        | 0.595 |
| news-ws-turkce                  | Android 2 - Android Browser 2.x        | 0.064 |
| news-ws-turkce                  | Android - Opera Mini 36.x        | 0.072 |
| news-ws-turkce                  | Windows Phone 8 - IE 11.x        | 0.080 |
| news-ws-turkce                  | Java - Opera Mini 8.x        | 0.082 |
| news-ws-turkce                  | Java - Opera Mini 4.x        | 0.116 |
| news-ws-turkce                  | iOS 7 - Safari 7.x        | 0.150 |
| news-ws-turkce                  | Windows 8 - IE 11.x        | 0.183 |
| news-ws-turkce                  | Windows 10 - IE 11.x        | 0.389 |
| news-ws-ukchina                  | Windows 7 - IE 9.x        | 0.052 |
| news-ws-ukchina                  | iOS 7 - Safari 7.x        | 0.052 |
| news-ws-ukchina                  | iOS - Safari 3.x        | 0.052 |
| news-ws-ukchina                  | Windows 10 - IE 11.x        | 0.765 |
| news-ws-ukchina                  | Android 4 - Android Browser 4.x        | 0.104 |
| news-ws-ukchina                  | Windows 7 - IE 11.x        | 1.169 |
| news-ws-ukchina                  | Windows 8 - IE 11.x        | 0.148 |
| news-ws-ukrainian                  | Android - Opera Mini 32.x        | 0.057 |
| news-ws-ukrainian                  | Android - Opera Mini 20.x        | 0.062 |
| news-ws-ukrainian                  | Windows 8 - IE 11.x        | 0.063 |
| news-ws-ukrainian                  | iOS 7 - Safari 7.x        | 0.070 |
| news-ws-ukrainian                  | Android - Opera Mini 35.x        | 0.086 |
| news-ws-ukrainian                  | Windows Phone 10 - Edge 15.x        | 0.108 |
| news-ws-ukrainian                  | Windows 10 - IE 11.x        | 0.132 |
| news-ws-ukrainian                  | Windows Phone 8 - IE 11.x        | 0.155 |
| news-ws-ukrainian                  | Java - Opera Mini 4.x        | 0.180 |
| news-ws-ukrainian                  | Android - Opera Mini 36.x        | 0.336 |
| news-ws-ukrainian                  | Windows 7 - IE 11.x        | 0.438 |
| news-ws-ukrainian                  | Android 4 - Android Browser 4.x        | 0.480 |
| news-ws-ukrainian                  | Android - Opera Mini 7.x        | 0.054 |
| news-ws-urdu                  | Windows 10 - IE 11.x        | 0.336 |
| news-ws-urdu                  | Android - Opera Mini 36.x        | 0.432 |
| news-ws-urdu                  | Android - Opera Mini 32.x        | 0.055 |
| news-ws-urdu                  | Android - Opera Mini 37.x        | 0.062 |
| news-ws-urdu                  | Windows 7 - IE 11.x        | 0.702 |
| news-ws-urdu                  | Unspecified - Opera Mini 4.x        | 0.080 |
| news-ws-urdu                  | Android 4 - Android Browser 4.x        | 0.868 |
| news-ws-urdu                  | Windows Phone 8 - IE 11.x        | 0.089 |
| news-ws-urdu                  | iOS 7 - Safari 7.x        | 0.105 |
| news-ws-urdu                  | Java - Opera Mini 4.x        | 1.195 |
| news-ws-urdu                  | Android - Opera Mini 35.x        | 0.128 |
| news-ws-urdu                  | Windows 8 - IE 11.x        | 0.151 |
| news-ws-urdu                  | Java - Opera Mini 8.x        | 0.193 |
| news-ws-urdu                  | Android - Opera Mini 7.x        | 0.197 |
| news-ws-uzbek                  | Android - Opera Mini 32.x        | 0.077 |
| news-ws-uzbek                  | Android - Opera Mini 30.x        | 0.077 |
| news-ws-uzbek                  | Windows 10 - IE 11.x        | 0.077 |
| news-ws-uzbek                  | Android - Opera Mini 33.x        | 0.088 |
| news-ws-uzbek                  | Java - Opera Mini 4.x        | 8.857 |
| news-ws-uzbek                  | Java - Opera Mini 8.x        | 0.099 |
| news-ws-uzbek                  | Android - Opera Mini 7.x        | 0.110 |
| news-ws-uzbek                  | Android - Opera Mini 20.x        | 0.153 |
| news-ws-uzbek                  | Windows Phone 8 - IE 11.x        | 0.153 |
| news-ws-uzbek                  | Android - Opera Mini 35.x        | 0.164 |
| news-ws-uzbek                  | Android - Opera Mini 36.x        | 0.230 |
| news-ws-uzbek                  | Java - Opera Mini 5.x        | 0.230 |
| news-ws-uzbek                  | Windows 7 - IE 11.x        | 0.252 |
| news-ws-uzbek                  | Android 2 - Android Browser 2.x        | 0.307 |
| news-ws-uzbek                  | iOS 7 - Safari 7.x        | 0.329 |
| news-ws-uzbek                  | Symbian - Opera Mini 7.x        | 0.384 |
| news-ws-uzbek                  | Android 4 - Android Browser 4.x        | 4.341 |
| news-ws-uzbek                  | Android - Opera Mini 11.x        | 0.055 |
| news-ws-uzbek                  | Android - Opera Mini 15.x        | 0.055 |
| news-ws-uzbek                  | Unspecified - Opera Mini 4.x        | 0.055 |
| news-ws-uzbek                  | Windows 10 - Edge 15.x        | 0.055 |
| news-ws-uzbek                  | Windows 8 - IE 11.x        | 0.066 |
| news-ws-vietnamese                  | iOS 6 - Safari 6.x        | 0.068 |
| news-ws-vietnamese                  | Windows 7 - IE 11.x        | 0.792 |
| news-ws-vietnamese                  | iOS 5 - Safari 5.x        | 0.096 |
| news-ws-vietnamese                  | Android 4 - Android Browser 4.x        | 0.147 |
| news-ws-vietnamese                  | Windows 8 - IE 11.x        | 0.156 |
| news-ws-vietnamese                  | Windows Phone 8 - IE 11.x        | 0.186 |
| news-ws-vietnamese                  | Java - Opera Mini 4.x        | 0.210 |
| news-ws-vietnamese                  | Android - Opera Mini 36.x        | 0.227 |
| news-ws-vietnamese                  | iOS 7 - Safari 7.x        | 0.245 |
| news-ws-vietnamese                  | Windows 10 - IE 11.x        | 0.307 |
| news-ws-vietnamese                  | Windows Phone 10 - Edge 15.x        | 0.056 |
| news-ws-yoruba                  | Android - Opera Mini 33.x        | 0.109 |
| news-ws-yoruba                  | Android - Opera Mini 31.x        | 0.109 |
| news-ws-yoruba                  | Unspecified - Opera Mini 4.x        | 1.157 |
| news-ws-yoruba                  | Android - Opera Mini 30.x        | 0.125 |
| news-ws-yoruba                  | Android - Opera Mini 28.x        | 0.141 |
| news-ws-yoruba                  | Android - Opera Mini 24.x        | 0.141 |
| news-ws-yoruba                  | Android 4 - Android Browser 4.x        | 1.423 |
| news-ws-yoruba                  | Android - Opera Mini 27.x        | 0.172 |
| news-ws-yoruba                  | Android - Opera Mini 11.x        | 0.172 |
| news-ws-yoruba                  | Android - Opera Mini 35.x        | 0.203 |
| news-ws-yoruba                  | Android - Opera Mini 20.x        | 0.219 |
| news-ws-yoruba                  | Android - Opera Mini 9.x        | 0.219 |
| news-ws-yoruba                  | Android - Opera Mini 7.x        | 2.236 |
| news-ws-yoruba                  | Android - Opera Mini 26.x        | 0.282 |
| news-ws-yoruba                  | Android - Opera Mini 15.x        | 0.282 |
| news-ws-yoruba                  | Android - Opera Mini 32.x        | 0.328 |
| news-ws-yoruba                  | Android - Opera Mini 36.x        | 0.500 |
| news-ws-yoruba                  | Android - Opera Mini 12.x        | 0.516 |
| news-ws-yoruba                  | Android - Opera Mini 10.x        | 0.063 |
| news-ws-yoruba                  | Android - Opera Mini 19.x        | 0.063 |
| news-ws-yoruba                  | Java - Opera Mini 8.x        | 0.063 |
| news-ws-yoruba                  | Java - Opera Mini 6.x        | 0.063 |
| news-ws-yoruba                  | Android - Opera Mini 16.x        | 0.673 |
| news-ws-yoruba                  | Java - Opera Mini 4.x        | 0.766 |
| news-ws-yoruba                  | Android - Opera Mini 23.x        | 0.078 |
| news-ws-yoruba                  | Windows Phone 8 - IE 11.x        | 0.078 |
| news-ws-zhongwen                  | Windows 7 - IE 10.x        | 0.057 |
| news-ws-zhongwen                  | Windows 10 - IE 11.x        | 0.960 |
| news-ws-zhongwen                  | Windows 7 - IE 9.x        | 0.109 |
| news-ws-zhongwen                  | Android 4 - Android Browser 4.x        | 0.116 |
| news-ws-zhongwen                  | iOS - Safari 3.x        | 0.118 |
| news-ws-zhongwen                  | Windows 7 - IE 11.x        | 1.680 |
| news-ws-zhongwen                  | Windows 8 - IE 11.x        | 0.216 |