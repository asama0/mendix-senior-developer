# Versions and upgrades

Checked against the Mendix documentation in December 2026. Recheck the LTS/MTS page
(docs.mendix.com/releasenotes/studio-pro/lts-mts/) for anything later.

## Releases

9.24 LTS, 10.24 LTS, 11.6 MTS, 11.12 LTS, 11.18 LTS (December 2026). Planned for June 2027:
11.24 LTS and 12.0. Mendix recommends the latest patch of the latest LTS. A monthly release gets
few patches, so avoid it for production unless the app needs the feature.

LTS support ends when the third following major version is released. MTS support ends three months
after the next major version.

## Procedure

1. Commit, back up the database, and work on a separate branch. Keep the upgrade apart from features.
2. Go through each major version in order (8 to 9 to 10 to 11), using the latest patch of each.
3. On the current major: update Marketplace modules and widgets and clear all deprecations.
   Do not delete and re-import modules, since that can lose data and settings.
4. Convert, then fix errors, then Java, then widgets and styling.
5. Test per role with a copy of production data. Watch the first startup, which changes the database.
6. Rolling back means restoring the old package **and** the database backup. Plan for both.

## Java

- 10.21 and later require Java 21.
- Java 25 can be chosen from 11.14. Java 21 is deprecated from that release and goes away in 12.
- Java Migration Tool (jar from the Mendix CDN, version in the docs). Preview with `-n` first:
  `java -jar jmt-<version>.jar rewrite --to-version 11.18 --studio-pro "<path>" --project-root "<app>" -n`
  The code must have compiled in the old version. Always pass both paths, or calls are missed.
- The *Update Assistant* pane lists deprecated Java calls (11.10) and Client API calls (11.17).

## 10 to 11: what breaks

- **Strings on the client:** `empty` and `''` are now different in nanoflows and pages, as in
  microflows. From 11.6.3 migrated apps keep the old behaviour until the setting is switched.
  Review every comparison with `''`, and use `trim($x) = ''` for blank checks.
- **Java:** deprecated APIs removed. See the table in `code.md`.
- **Runtime:** an invalid enumeration value or setting a calculated attribute always throws. System
  attributes such as changedDate update on commit, not on change. *Delete* on a list always clears it.
- **Security:** `System.ShowHomePage` applies entity access.
- **Workflows:** *on state change* handlers removed. Use workflow event handlers.
- **Client:** React is the default for new apps. Dojo is deprecated and removed in 12. Turn on the
  React client in App Settings while still on 11, and replace Dojo widgets.
- **React 19** from 11.6: update every widget.
- **MariaDB/MySQL:** a custom JDBC URL must start with `jdbc:mariadb:`.
- **S3 storage** from 11.6: region must match the bucket, V2 signatures are not supported, and
  client-side encryption is AES only. Migrate files encrypted otherwise before upgrading.
- **Atlas 4** is optional and moves from SASS to CSS variables.
- Data from Mendix 6 must run once on Mendix 10 before going to 11.

## Preparing for 12

Remove Dojo, move to Java 25, switch `Consumer` listeners to `BiConsumer`, and change add-on and
solution modules to app modules (deprecated in 11.18). Check the release notes for the full list.
