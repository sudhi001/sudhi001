<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img src="assets/hero-light.svg" alt="Sudhi S — Technical Architect · healthcare, insurance and identity systems" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://sudhi.in"><img src="https://img.shields.io/badge/sudhi.in-0F1722?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="mailto:support@sudhi.in"><img src="https://img.shields.io/badge/support@sudhi.in-0D9488?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/sudhis"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://x.com/su_dhi"><img src="https://img.shields.io/badge/@su__dhi-0F1722?style=for-the-badge&logo=x&logoColor=white" alt="X"></a>
  <a href="https://bsky.app/profile/sudhis.bsky.social"><img src="https://img.shields.io/badge/Bluesky-0284C7?style=for-the-badge&logo=bluesky&logoColor=white" alt="Bluesky"></a>
</p>

<br>

I build systems end to end — Flutter and native mobile clients, the JVM/Go/Python services behind them, and the data pipelines that make them useful. Most of my work is in regulated domains, so HL7, encryption and identity are daily concerns rather than afterthoughts.

Technical Architect at **[Stabilix Solutions](https://www.stabilix.com)** since 2013, working from Trivandrum, Kerala.

> **Currently** — [Melo](https://themelo.in), a free internet radio directory on iOS, Android, watch, TV and car; DartRosa, a Dart and Flutter port of the ODK XForms engine; HL7 v2 developer tooling in Rust; [indus](https://github.com/sudhi001/indus), a Rust CLI for releasing apps to the PhonePe Appstore; native-backed Flutter storage plugins and Go service libraries. Distributed through Homebrew, crates.io and pub.dev.

<br>

## Featured work

<table>
<tr>
<td colspan="2" valign="top">

### [Melo — free internet radio, in the languages you speak](https://themelo.in)
<sub>**Rust** server · **SwiftUI** (iOS, watchOS, tvOS, App Clip, widgets) · **Kotlin / Compose** (Android, Wear OS, Android Automotive) · SQLite</sub>

[![Website](https://img.shields.io/badge/themelo.in-0F1722?style=flat-square&logo=googlechrome&logoColor=white)](https://themelo.in)
[![App Store](https://img.shields.io/badge/App_Store-0D9488?style=flat-square&logo=apple&logoColor=white)](https://apps.apple.com/app/melo-live-radio/id6814779246)
[![Google Play](https://img.shields.io/badge/Google_Play-0284C7?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=in.sudhi.app.melo)

A directory of **40,000+ live radio stations in 100+ languages**, plus podcasts, with one catalogue serving the website and native apps on every screen: phone, tablet, watch, TV, car (CarPlay and Android Auto) and widgets. Melo never hosts or rebroadcasts audio. Each device connects straight to the broadcaster.

Built and run solo: a Rust + SQLite server for the site, API and full-text search across stations, podcasts and transcripts; Python tooling that harvests and verifies streams; and Fastlane release pipelines for both stores. **No ads and no tracking.** It counts requests, not people.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [hl7probe](https://github.com/sudhi001/hl7probe)
<sub>**Rust** · command-line tool · MIT</sub>

Decodes and validates HL7 v2 messages in the terminal. Renames `PID-5` to *Patient Name*, turns `19850312` into *1985-03-12, age 41*, and reports exactly what a receiving hospital system would reject.

No server, no configuration — one binary, one answer.

```sh
brew install sudhi001/tap/hl7probe
```

</td>
<td width="50%" valign="top">

### [DartRosa](https://github.com/sudhi001/dartrosa)
<sub>**Dart** · Flutter · Apache-2.0</sub>

[![pub](https://img.shields.io/pub/v/dartrosa?style=flat-square&logo=dart&logoColor=white&color=0D9488)](https://pub.dev/packages/dartrosa)
[![points](https://img.shields.io/pub/points/dartrosa?style=flat-square&color=0284C7)](https://pub.dev/packages/dartrosa/score)

A faithful port of **JavaRosa**, the XForms engine inside ODK Collect, plus a Flutter form renderer. ODK forms behave exactly as in Collect on Android, iOS, web, desktop and servers.

Checked against real JavaRosa traces on 401 conformance forms — zero differences. Eight packages: entities, encryption, OpenRosa, calendars and more.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [FormStack](https://pub.dev/packages/formstack)
<sub>**Dart** · Flutter package</sub>

[![pub](https://img.shields.io/pub/v/formstack?style=flat-square&logo=dart&logoColor=white&color=0D9488)](https://pub.dev/packages/formstack)
[![likes](https://img.shields.io/pub/likes/formstack?style=flat-square&color=0284C7)](https://pub.dev/packages/formstack/score)
[![downloads](https://img.shields.io/pub/dm/formstack?style=flat-square&color=0284C7)](https://pub.dev/packages/formstack)

A cross-platform **ResearchKit and ODK alternative** for Flutter. Build dynamic forms and surveys across 35 input types from a declarative spec instead of hand-written screens.

</td>
<td width="50%" valign="top">

### [native_datastore](https://pub.dev/packages/native_datastore)
<sub>**Dart** · Flutter plugin</sub>

[![pub](https://img.shields.io/pub/v/native_datastore?style=flat-square&logo=dart&logoColor=white&color=0D9488)](https://pub.dev/packages/native_datastore)
[![likes](https://img.shields.io/pub/likes/native_datastore?style=flat-square&color=0284C7)](https://pub.dev/packages/native_datastore/score)
[![points](https://img.shields.io/pub/points/native_datastore?style=flat-square&color=0284C7)](https://pub.dev/packages/native_datastore/score)

Persistent key-value storage backed by **Android Jetpack DataStore** and **iOS UserDefaults** — the modern replacement for SharedPreferences.

[Documentation site](https://sudhi001.github.io/native_datastore/) · wiki guides · security policy

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [TOML → Android strings.xml](https://plugins.jetbrains.com/plugin/24122-toml-to-android-strings-xml)
<sub>**Kotlin** · JetBrains Marketplace</sub>

[![downloads](https://img.shields.io/jetbrains/plugin/d/24122?style=flat-square&logo=jetbrains&logoColor=white&color=0D9488)](https://plugins.jetbrains.com/plugin/24122-toml-to-android-strings-xml)

IDE plugin that converts TOML localisation files into Android string resources, removing a manual step from the release process.

Companion widget: [toml_viewer](https://pub.dev/packages/toml_viewer) renders TOML as an interactive tree in Flutter.

</td>
<td width="50%" valign="top">

### [flutter_crypto_security](https://github.com/sudhi001/flutter_crypto_security) + [crypto_utils](https://github.com/sudhi001/crypto_utils)
<sub>**Dart** and **Go**</sub>

Matched client and server halves of a single crypto contract — RSA/AES encryption with signature verification, proven against each other by a [cross-platform test harness](https://github.com/sudhi001/encryption_cross_platform_test_flutter_golang).

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### [indus](https://github.com/sudhi001/indus)
<sub>**Rust** · command-line tool · MIT</sub>

[![crates.io](https://img.shields.io/crates/v/indus-cli?style=flat-square&logo=rust&logoColor=white&color=0D9488)](https://crates.io/crates/indus-cli)
[![release](https://img.shields.io/github/v/release/sudhi001/indus?style=flat-square&color=0284C7)](https://github.com/sudhi001/indus/releases/latest)

Releases Android apps to the **PhonePe Appstore** (formerly Indus Appstore) from the terminal or CI, in the spirit of App Store Connect tooling. It uploads APK, AAB and APKS builds, edits listing titles and descriptions in Indian languages, lists versions and APKs, and cancels reviews. It covers the store's full developer API.

Keys live in the OS keychain, output is table/JSON/Markdown, and exit codes are CI-friendly.

```sh
brew install sudhi001/tap/indus
```

</td>
</tr>
</table>

<details>
<summary><b>More open source</b></summary>
<br>

**Backend libraries — Go**
- [kafka-event-consumer](https://github.com/sudhi001/kafka-event-consumer) — Kafka consumer library with a configurable parallel worker pool and built-in health monitoring
- [badger_db_wrapper](https://github.com/sudhi001/badger_db_wrapper) — ergonomic wrapper over BadgerDB

**Healthcare**
- [HL7_TO_JSON_WITH_FAST_API](https://github.com/sudhi001/HL7_TO_JSON_WITH_FAST_API) — HIPAA-conscious HL7 parsing service

**Developer tooling**
- [AndroidMacroBenchmarkViewer](https://github.com/sudhi001/AndroidMacroBenchmarkViewer) — visualise Android macrobenchmark output in the browser
- [logger_server](https://github.com/sudhi001/logger_server) — remote logging console for mobile developers
- [SFormUI](https://github.com/sudhi001/sfromui) — React form-wizard UI generated from JSON

**IoT**
- [SmartTerrarium](https://github.com/sudhi001/SmartTerrarium) + [SmartIOTConnect](https://github.com/sudhi001/SmartIOTConnect) — ESP32 terrarium irrigation driven by temperature and soil humidity, with a Flutter app that provisions the board over BLE
- [L_Spectra_Guardian](https://github.com/sudhi001/L_Spectra_Guardian) — ESP8266 air-quality and proximity monitor

**Earlier work**
- [couchbase-lite-java-plug](https://github.com/sudhi001/couchbase-lite-java-plug) — Couchbase Lite / Nitrite DB integration for JavaFX
- [UIGridView](https://github.com/sudhi001/UIGridView) — memory-efficient list adapters for Android
- [Bismillah](https://github.com/sudhi001/Bismillah) — Islamic prayer times app

</details>

<br>

## Tech

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS">
</p>

<details>
<summary><b>Full stack, by category</b></summary>
<br>

| | |
|---|---|
| **Languages** | Java · Kotlin · Swift · Dart · Python · Go · Rust · JavaScript · C# · C · C++ · Objective-C · PHP |
| **Mobile** | Flutter · Android (native) · iOS (native) · KMP/KMM · React Native · Ionic |
| **Backend & web** | Spring / Spring Cloud · Javalin · FastAPI · Flask · Node.js · .NET · Vapor · Next.js · React |
| **Desktop** | Flutter · SwiftUI · JavaFX · Electron |
| **Data & ML** | PyTorch · TensorFlow / TF Lite · Keras · CoreML · Spark · NiFi · Hive · Impala · Kudu |
| **Databases** | PostgreSQL · MySQL · MongoDB · SQLite · BadgerDB · Realm · Couchbase Lite · Neo4j |
| **Messaging** | Kafka · RabbitMQ · ActiveMQ · ZeroMQ · MQTT |
| **Protocols & formats** | REST · gRPC · GraphQL · WebSocket · WebRTC · SOAP · HL7 v2 · Protobuf · Avro · Parquet |
| **Cloud & serverless** | AWS (EC2, S3, SNS, SQS, CloudFront, Amplify) · Firebase · Supabase |
| **CI/CD & tooling** | GitHub Actions · Jenkins · Fastlane · Homebrew · Playwright |
| **Embedded** | ESP32 · ESP8266 · Raspberry Pi · Arduino · MicroPython · Embedded Swift |
| **Architecture** | Microservices · MVVM · MVI · VIPER · MVP · MVC |

</details>

<br>

## Experience

**Technical Architect** · Stabilix Solutions · *2013 – present*
Architect systems across healthcare, insurance and identity: big-data analytics pipelines, VOIP and chat frameworks, recommendation engines, and cross-platform Flutter applications spanning mobile, web and desktop. Mentor engineers and translate business requirements into technical design.

**Software Engineer** · Zayan Infotech · *2012 – 2013*
Full-stack development across hospitality, education and utility products; led system integration testing.

<sub>Full history on <a href="https://www.linkedin.com/in/sudhis">LinkedIn</a>.</sub>

<br>

---

<p align="center">
  <sub>
    <a href="https://sudhi.in"><b>sudhi.in</b></a>
    &nbsp;·&nbsp;
    <a href="mailto:support@sudhi.in">support@sudhi.in</a>
    &nbsp;·&nbsp;
    <a href="https://www.linkedin.com/in/sudhis">LinkedIn</a>
  </sub>
</p>
