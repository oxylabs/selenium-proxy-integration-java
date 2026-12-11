# Oxylabs’ Residential Proxies integration with Selenium using Java

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-java&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-java&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-java&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-java&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[<img src="https://img.shields.io/static/v1?label=&message=Java&color=brightgreen" />](https://github.com/topics/java) [<img src="https://img.shields.io/static/v1?label=&message=Selenium&color=orange" />](https://github.com/topics/selenium) [<img src="https://img.shields.io/static/v1?label=&message=Web-Scraping&color=yellow" />](https://github.com/topics/web-scraping) [<img src="https://img.shields.io/static/v1?label=&message=Rotating%20Proxies&color=blueviolet" />](https://github.com/topics/rotating-proxies)

- [What is Selenium proxy integration in Java?](#what-is-selenium-proxy-integration-in-java)
- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Requirements](#requirements)
- [Running the Code](#running-the-code)
  - [Compiling the Source Code](#compiling-the-source-code)
  - [Running the Jar](#running-the-jar)
- [Proxy Authentication](#proxy-authentication)
- [Testing Proxy Connection](#testing-proxy-connection)
- [Getting Country Specific Proxy](#getting-country-specific-proxy)
- [SSL Support](#ssl-support)
  - [Installation Certificate for macOS](#installation-certificate-for-macos)
  - [Installation Certificate for Windows](#installation-certificate-for-windows)
- [Understanding the Code](#understanding-the-code)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is Selenium proxy integration in Java?

[Selenium](https://www.selenium.dev/) drives a real browser from code; in Java that is the
`WebDriver` API. Integrating a proxy means pointing the browser at an Oxylabs exit node so the
pages it loads are fetched through that address.

The difficulty is authentication: Selenium's own `Proxy` class has no reliable way to send a
username and password to the browser, so this project puts a local forwarding proxy in front,
which holds the credentials and forwards traffic to
[Oxylabs' Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-java&groupid=877). The code below is complete and runnable, including
the SSL certificate steps that setup requires.

## Introduction

Integrating proxies that need authorization using the Selenium framework and Java programming 
language can be challenging. 

This tutorial contains complete code demonstrating how [Oxylabs’ Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-java&groupid=877) can be 
easily integrated with Selenium using Java. 

## Prerequisites

- Download and install [Maven](https://maven.apache.org/download.cgi).
- Download and install [Java SE Development Kit](https://www.oracle.com/java/technologies/downloads/).
- Download and install [Google Chrome](https://www.google.com/chrome).

## Requirements

To make this integration easier, we used [BrowserMob Proxy](https://github.com/lightbody/browsermob-proxy) 
as a middle layer. It runs proxies locally in JVM and allows chaining of Oxylabs' authenticated proxies. 
If you’re using Maven, add this dependency to the `pom.xml` file:

```xml

<dependency>
    <groupId>net.lightbody.bmp</groupId>
    <artifactId>browsermob-core</artifactId>
    <version>2.1.5</version>
</dependency>
```

The other library used in this project – [WebDriverManager](https://github.com/bonigarcia/webdrivermanager), 
is optional. It just makes downloading and setting up [Chrome Driver](https://chromedriver.chromium.org/downloads) 
easier. To use this library, include the following dependency in `pom.xml` file:

```xml

<dependency>
    <groupId>io.github.bonigarcia</groupId>
    <artifactId>webdrivermanager</artifactId>
    <version>5.0.2</version>
</dependency>
```

If you don’t want to use WebDriverManager, download the Chrome Driver and set the system property as follows:

```java
System.setProperty("webdriver.chrome.driver","/path/to/chromedriver");
```

## Running the Code

### Compiling the Source Code

This is a maven project. To compile this project, run the following command from terminal:

```shell
mvn clean package
```

This will create the file `oxylabs.io-jar-with-dependencies.jar` in the `target` folder.

### Running the Jar

To run the jar, execute the following command from the terminal:

```shell
java -cp target/oxylabs.io-jar-with-dependencies.jar ProxyDemo
```

## Proxy Authentication

Open [ProxySetup.java](src/main/java/ProxySetup.java) file and update your username, password, and endpoint.

```java
static final String ENDPOINT="pr.oxylabs.io:7777";
static final String USERNAME="yourUsername";
static final String PASSWORD="yourPassword";
```

You shouldn’t include the prefix `customer-` in the `USERNAME.` This will be added in the code for country-specific proxies.

## Testing Proxy Connection

Open this project in IDE, open the [ProxySetup.java](src/main/java/ProxySetup.java) file, and run the `main()` function. 
This will print two IP addresses.

- The first IP address will be completely random;
- The second IP address will be a country-specific IP address in Germany.

## Getting Country Specific Proxy

Open [ProxyDemo.java](src/main/java/ProxyDemo.java) file and send a two-letter country code to the function `CountrySpecficIPDemo`.

```java
countrySpecificIPDemo("DE");
```

The value of this parameter is a case-insensitive country code in two-letter [3166-1 alpha-2 format](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2). For example, `DE` for 
Germany, `GB` for the United Kingdom, etc. For more details, see Oxylabs’ [documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings/select-country?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-java&groupid=877).

## SSL Support

This code uses BrowserMob Proxy, which supports full MITM. 

You may still see invalid certificates warnings. To solve this, install the [ca-certificate-rsa.cer](certificates/ca-certificate-rsa.cer) file in your browser or HTTP client. Alternatively you can generate your own private key rather than using the .cer files distributed with repository.

### Installation Certificate for macOS
- Open Keychain Access
- Selct `System` on left bar
- Click the padlock icon next to `System` and enter your password when prompted
- Select `Certificates` tab on the top
- Drag and drop the `ca-certificate-rsa.cer` file into the `Certificates` tab. You will notice a new certificate appears in the `Certificates` tab with the name `LittleProxy MITM`.

![](images/Keychain.png)
- Right click the certificate and select `Get Info`
- Select `Always Trust`, close the dialog, and enter password again when promoted
  
![](images/mcos_trust.png)



### Installation Certificate for Windows

- Open the `ca-certificate-rsa.cer` file in Windows Explorer.
- Right click the file, and select `Install`.
- In the Certificate Import Wizard window, click `Browse` and select `Trusted Publishers`. Click `OK` to continue.

![](images/Windows_Step1.png)
- If you see a Security Warning, select `Yes`.

![](images/Windows_Step2.png)
- Follow the wizard to complete the installation.

## Understanding the Code

All the complexity of setting up BrowserMob Proxy and Chrome Options is hidden in
the [ProxyHelper](src/main/java/ProxyHelper.java) class.

In most cases, you should be able to use this file directly without any change.

To create a Chrome Driver instance, go through a two-step process as follows:

First, create an instance of `BrowserMobProxyServer`. This is where you need to provide the proxy endpoint, username, and password.

The fourth parameter is a two-letter country code. If you don’t need a country-specific proxy, set it to `null`:

```java
BrowserMobProxyServer proxy=ProxyHelper.getProxy(
        ProxySetup.ENDPOINT,
        ProxySetup.USERNAME,
        ProxySetup.PASSWORD,
        countryCode)
```

Next, call the `ProxyHelper.getDriver()` function.

This function takes up two parameters -`BrowserMobProxyServer` and a `boolean` headless. To run the browser in headless mode, send `true`:

```java
WebDriver driver=ProxyHelper.getDriver(proxy,true);
```

`driver` is an instance of Chrome Driver.

Now, you should write your code to use the Chrome Driver.

Before exiting, remember to close the driver and stop the proxy:

```java
driver.quit();
proxy.stop(); 
```

## Practical use cases

| Use case | What the integration gives you |
| --- | --- |
| Rendered page collection | A full browser render of a page, fetched through a chosen exit IP |
| Geo-targeted browsing | The same page loaded from a specific country entry node |
| Authenticated proxy flows | Username-and-password proxies used from Selenium, which the WebDriver API does not handle on its own |
| Session-based journeys | A multi-step flow held on a consistent IP across page loads |
| Cross-browser testing | The same checks run from several regions as part of a JVM test suite |
| Ad and content verification | What a page renders in a given market, rather than what it is meant to render |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS and SOCKS5, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.9% uptime, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Why can't I just set the proxy on the WebDriver options?

You can set the address that way, but Chrome and Firefox will not accept a username and password from the WebDriver `Proxy` object — the browser shows a credentials dialog instead. The local forwarding proxy in this project exists to answer that dialog for you.

### Do I have to install the certificate?

Yes, for HTTPS targets. The local proxy terminates TLS so it can forward authenticated requests, so the machine running the test has to trust its certificate. The macOS and Windows steps are below.

### How do I choose the country the traffic comes from?

Use that country's entry node, or set the country in the proxy username. See the [location settings documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-java&groupid=877).

### Does this work with headless Chrome?

Yes — the proxy sits between the browser and the internet, so it makes no difference whether the browser has a window. Remember to stop the local proxy as well as the driver when the run ends.

## Learn more

- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-java&groupid=877) — the product used in this guide
- [Residential Proxies documentation](https://developers.oxylabs.io/products/proxies/residential-proxies?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-java&groupid=877)
- [Pricing](https://oxylabs.io/pricing/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-java&groupid=877)
- [Selenium proxy integration in Python](https://github.com/oxylabs/selenium-proxy-integration-python) — the same guide for Python
- [All proxy integrations](https://github.com/oxylabs/proxy-integrations)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-java&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
