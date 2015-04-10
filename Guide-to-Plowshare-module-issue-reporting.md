# Guide to Plowshare module issue reporting

## Introduction

This documentation is related to Plowshare modules, not Plowshare core. Module and core are separated in two different git repositories.
Before creating a new issue, check that it is not already [listed](https://github.com/mcrapet/plowshare-modules-legacy/issues) in the issue list.

**Attention**: Generated logs can contain your credentials (account login data specified with `-a` or `-b` command line switches). Be sure to remove them before posting.

## How to report a bug for plowdown

Check list:
- Be sure to use the latest revision of `plowshare-modules-legacy`. Check [here](https://github.com/mcrapet/plowshare-modules-legacy).
- Try your URL in a real browser (firefox, opera, etc). Upstream can be broken!
- You IP might be blacklisted or in some rare case the service may not be available for your country. Try with a foreign HTTP proxy.

This is **mandatory** to attach full log (`-v4`):
```
plowdown -v4 -r0 --no-plowsharerc --no-color <url> &>log.txt
```

**Note**: If using account, edit log file and wildcard your credentials.

Information to mention in issue content:
- Anonymous, free account or premium account?
- Plowshare (core) version. For example: `v2.0.1`.

Guidelines:
- Explain your issue as close as possible! Use English language.
- Add possible steps to reproduce the problem.
- Set a proper issue summary: put module name and problem.

## How to report a bug for plowup

Check list:
- Be sure to use the latest revision of `plowshare-modules-legacy`. Check [here](https://github.com/mcrapet/plowshare-modules-legacy).
- Try uploading using a real browser (firefox, opera, etc). Upstream can be broken!
- You IP might be blacklisted or in some rare case the service may not be available for your country. Try with a foreign HTTP proxy.

This is **mandatory** to attach full log (`-v4`):
```
plowup -v4 -r0 --no-plowsharerc --no-color <module> <filename> &>log.txt
```

**Note**: If using account, edit log file and wildcard your credentials.

Information to mention in issue content:
- Anonymous, free account or premium account?
- Plowshare (core) version. For example: `v2.0.1`.