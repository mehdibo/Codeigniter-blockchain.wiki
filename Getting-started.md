## Contents
  * [Getting Started](#getting-started)
  * [Installation](#installation)

## Getting started
To use the Codeigniter-blockchain library you have to [Install the Blockchain Wallet Service](https://github.com/blockchain/service-my-wallet-v3#installation) and [run it](https://github.com/blockchain/service-my-wallet-v3#examples).

## Installation
### Composer
If you have composer installed you can run
```sh
composer require mehdibo/codeigniter-blockchain
```
**First time using composer**

Open a terminal (commands in windows), the commands here are for Linux but you can find the equivalent in windows.

1. First thing you should do is [install composer](https://getcomposer.org/doc/00-intro.md)

2. Go to your application folder: `cd application`

3. Install the library: `composer require mehdibo/codeigniter-blockchain`

4. Copy the content of [`config/blockchain.php`](/config/blockchain.php) to your `application/config/blockchain.php`

5. Go to `application/config/config.php` and set `composer_autoload` to `TRUE`


### Manually

1. Download the [latest release](https://github.com/mehdibo/Codeigniter-blockchain/releases).

2. Copy `libraries/Blockchain.php` to `application/libraries` and `config/blockchain.php` to `application/config`.