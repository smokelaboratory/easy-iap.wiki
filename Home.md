# EasyIAP

EasyIAP is a kotlin-based wrapper on Android's In-App purchases to achieve efficient purchase flow. 

## Topics
* [Features](#features)
* [Installation](#Installation)
* [Usage](#Usage)

## Features

* Written in Kotlin
* No boilerplate code
* Easy initialisation
* Supports InApp & Subscription products
* Simple configuration for consumable products

## Installation

### Gradle Dependency

* Add the JitPack repository to your **project level build.gradle** file.

```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

* Add the library dependency in your **app level build.gradle** file.

```
dependencies {
    implementation 'com.github.smokelaboratory:easy-iap:1.0.0'
}
```

## Usage

#### Establishing connection with Play console

```kotlin
easyIapConnector = EasyIapConnector(this, "...")
            .setInAppProductIds(listOf("id1", "id2"))   /*pass the list of INAPP IDs*/
            .setSubscriptionIds(listOf("id1", "id2"))   /*pass the list of SUBS IDs*/
            .setConsumableProductIds(listOf("id1", "id2"))  /*pass the list of consumable product IDs*/
            .autoAcknowledge()  /*to enable auto acknowledgement*/
            .connect()
```

#### Receiving events

```kotlin
easyIapConnector.setOnInAppEventsListener(object : InAppEventsListener {

            override fun onSubscriptionsFetched(skuDetailsList: List<DataWrappers.SkuInfo>) {
                /*provides list of product details of subs type*/
            }

            override fun onInAppProductsFetched(skuDetailsList: List<DataWrappers.SkuInfo>) {
                /*provides list of product details of inapp type*/
            }

            override fun onPurchaseAcknowledged(purchase: DataWrappers.PurchaseInfo) {
                /*callback after purchase being acknowledged*/
            }

            override fun onProductsPurchased(purchases: List<DataWrappers.PurchaseInfo>) {
                /*provides recent purchases*/
            }

            override fun onError(inAppConnector: EasyIapConnector, result: DataWrappers.BillingResponse?) {
                /*provides error message if anything goes wrong*/
            }
        })
```

#### Making a purchase

```kotlin
easyIapConnector.makePurchase("<sku>")
```

## License

```
   Copyright © 2020 smokelaboratory

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```