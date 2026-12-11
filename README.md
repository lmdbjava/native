[![Build](https://github.com/lmdbjava/native/workflows/Build/badge.svg)](https://github.com/lmdbjava/native/actions)
[![Maven Central](https://img.shields.io/maven-central/v/org.lmdbjava/native.svg?maxAge=3600)](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.lmdbjava%22%20AND%20a%3A%22native%22)
[![License](https://img.shields.io/badge/license-OpenLDAP-blue.svg?maxAge=2592000)](http://www.openldap.org/software/release/license.html)

# LMDB Native Libraries

Compiled LMDB native libraries for Linux (glibc/musl), macOS and Windows on x86_64 and aarch64.

**If you are using LMDB from Java, use the [LmdbJava](https://github.com/lmdbjava/lmdbjava) project instead.** This artifact is a dependency of LmdbJava.

### Command line tools

Each release also publishes LMDB's own command line tools for every platform, in a `tools` archive:

* `mdb_stat` shows statistics for an environment and its databases, including page usage and readers
* `mdb_copy` copies an environment, which is safe while it is in use, and with `-c` compacts the copy
* `mdb_dump` exports databases to a portable text format
* `mdb_load` imports databases from that format

First set `VERSION` to the release wanted, as listed on [Maven Central](https://central.sonatype.com/artifact/org.lmdbjava/native/versions). Migrating data between LMDB versions needs `mdb_dump` from the old release and `mdb_load` from the new one.

```bash
VERSION=w.x.y-z
```

Or use the latest release:

```bash
VERSION=$(curl -fs https://repo1.maven.org/maven2/org/lmdbjava/native/maven-metadata.xml \
  | sed -n 's:.*<release>\(.*\)</release>.*:\1:p')
echo $VERSION
```

Then download that release's `tools` archive with Maven:

```bash
mvn dependency:copy -Dartifact=org.lmdbjava:native:$VERSION:tar.gz:tools -DoutputDirectory=.
```

Or without Maven:

```bash
curl -fLO https://repo1.maven.org/maven2/org/lmdbjava/native/$VERSION/native-$VERSION-tools.tar.gz
```

Then extract it and run the tool for your platform:

```bash
tar xzf native-$VERSION-tools.tar.gz
lmdbjava-native-$VERSION-tools/x86_64-linux-gnu/mdb_stat -V
```

### Updating LMDB

```bash
cd lmdb
git fetch --tags
git checkout LMDB_0.9.XX
cd ..
git add lmdb
```

### Releasing

```bash
mvn release:clean release:prepare
```

### License

LMDB (and this repository for simplicity) is licensed under [The OpenLDAP Public License](http://www.openldap.org/software/release/license.html).
