# Discover Vanilla releases from an undocumented terraria.org endpoint

New Vanilla Server versions used to be added to `template/vanilla-versions` by hand. Now a daily check finds them
through `https://terraria.org/api/get/dedicated-servers-names`, adds them to that file and trims it to the newest
version of each of the 5 newest Release lines. The endpoint is undocumented and lists only the current server file
(e.g. `terraria-server-1462.zip`), but it is the only source run by the same site that hosts the downloads. The check
treats it as untrusted. It reads the Server version from the file name only when the name has exactly 4 digits, one
per part. If the name is ambiguous, the entries disagree, the version is older than the one already listed for its
Release line, or the download URL does not answer with a zip, the check fails and changes nothing. A person then
adds the line by hand.

## Considered Options

- **Request the URLs of likely next versions** (`1463`, `1470`, …): rejected. It guesses, and it misses releases
  that skip numbers.
- **Read the Terraria wiki's version history**: rejected. It is a third party and means parsing HTML.

## Consequences

If terraria.org changes or removes the endpoint, the daily check fails and GitHub emails the owner. The fallback is
to edit `template/vanilla-versions` by hand, which still works because the weekly build reads that file.
