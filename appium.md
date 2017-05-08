# Introduction to Appium
![appium](https://juliatrainings.files.wordpress.com/2017/05/picture11.jpg?w=300&h=172)

Appium is an open-source tool for automating native, mobile web, and hybrid applications on iOS and Android platforms.



Native apps are those written using the iOS, Android, or Windows SDKs. Mobile web apps are web apps accessed using a mobile browser (Appium supports Safari on iOS and Chrome or the built-in ‘Browser’ app on Android). Hybrid apps have a wrapper around a “webview” – a native control that enables interaction with web content. Projects like Phonegap, make it easy to build apps using web technologies that are then bundled into a native wrapper, creating a hybrid app.

Importantly, Appium is “cross-platform”: it allows you to write tests against multiple platforms (iOS, Android, Windows), using the same API.

![appium](https://juliatrainings.files.wordpress.com/2017/05/picture32.jpg?w=344&h=152)

This enables  code reuse between iOS, Android, and Windows testsuites.Importantly, Appium is “cross-platform”: it allows you to write tests against multiple platforms (iOS, Android, Windows), using the same API. This enables code reuse between iOS, Android, and Windows testsuites.

APPIUM PHILOSOPHY

Appium was designed to meet mobile automation needs according to a philosophy outlined by the following four tenets:

You shouldn’t have to recompile your app or modify it in any way in order to automate it.
You shouldn’t be locked into a specific language or framework to write and run your tests.
A mobile automation framework shouldn’t reinvent the wheel when it comes to automation APIs.
A mobile automation framework should be open source, in spirit and practice as well as in name!
APPIUM DESIGN

So how does the structure of the Appium project live out this philosophy? We meet requirement #1 by using vendor-provided automation frameworks under the hood. That way, we don’t need to compile in any Appium-specific or third-party code or frameworks to your app. This means you’re testing the same app you’re shipping. The vendor-provided frameworks we use are:

iOS: 9.3+ Apple’s XCTest
Android 4.2+: Google’s UiAutomator
Android 2.3+: Google’s Instrumentation. (Instrumentation support is provided by bundling a separate project, Selendroid)
Windows: Microsoft’s WinAppDriver
SUPPORTED PLATFORMS

iOS
Android
Windows
FirefoxOS
For more information and APPIUM  training online

visit: [appium online training](https://mindmajix.com/appium-training)

Contact Info:

Mindmajix Technologies Inc
USA : +1-201 3780 518
IND : +91 9246333245
Email: INFO@MINDMAJIX.COM