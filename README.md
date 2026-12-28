# Cinch

Cinch makes a searchable inventory of large files. It lists the files under
the current directory and includes any checksums it finds.

From WordNet 3.0 (2006)

> **cinch**
>
> - **noun** any undertaking that is easy to do

## Install

Compile from source and install to `/usr/local/bin`:

```sh
make
make install
```

Depending on your file system permission configuration, you may need to prefix the `make install` command with `sudo`.
If you want to install cinch to other directory, please edit the `config.mk` file.
The Makefile is compatible with both GNU and BSD make.

## Usage

Run `cinch` from the directory you want to scan. For example, to inventory
an external drive mounted at `/mnt/archive`, save the listing in your home
directory:

```sh
cd /mnt/archive && cinch > "$HOME/archive.jsonl"
```

Keep the output outside the directory being scanned. Otherwise the shell
creates the output file before Cinch starts, and it can appear in its own
inventory. Diagnostics go to standard error.

Run `cinch --help` for a reminder or `cinch --version` for the version.
From the source directory, run `go doc .` for the command documentation.

### Example

Try this in an empty directory with `cinch` on your path:

```sh
mkdir notes
printf 'hello\n' > notes/greeting.txt
printf abc > sample.txt
printf 'sample.txt 352441c2\n' > sample.txt.crc32
cinch
```

The checksum file supplies a field on the second record:

```jsonl
{"Path":"notes/greeting.txt","Size":6}
{"Path":"sample.txt","Size":3,"CRC32":"352441c2"}
```

### Inventory format

Cinch writes one [JSON Lines](https://jsonlines.org/) record per regular
file to standard output. Keep one inventory per drive or host so you can
search it with `grep` and compare scans with `diff`.

| Field | Type | Meaning |
| --- | --- | --- |
| `Path` | string | Path relative to the directory where you ran Cinch |
| `Size` | integer | File size in bytes |
| `CRC32`, `MD5`, `SHA1`, `SHA256`, `SHA512` | string | Optional checksums, omitted when unavailable |

### Checksums

Cinch reads existing checksums without computing or verifying them. This
lets you inventory large files without reading their contents. A file can
have several checksums or none at all.

Append `.crc32`, `.md5`, `.sha1`, `.sha256` or `.sha512` to the full file
name to supply a checksum. Cinch expects exactly two whitespace-separated
fields and takes the **second** as the checksum, as in the example above.
If the checksum comes first, Cinch will record the filename instead.

For SHA1, Cinch falls back to `.sha` if it cannot read a value from `.sha1`.
For SHA256, the `user.shatag.sha256` extended attribute takes precedence
over the `.sha256` file.

### What the scan skips

- Hidden files and directories (names starting with a dot).
- Files and directories ending in `.bkp`, `.backup`, `.bup`, `.attic` or `.borg`.
- Checksum files with the suffixes above and files ending in `.directory`.
- Symbolic links and other non-regular files.

## Design

Use your usual tools to move, copy and delete files. Cinch records each
path independently and does not track copies. If you rely on extended
attributes, check that your copy and backup tools preserve them.

An inventory contains metadata only. Back up the directory separately
with a tool such as Borg or Time Machine.

## Reference

You may have interests in the following projects:

- git-annex
- [shatag](https://bitbucket.org/maugier/shatag)
- [shattr](https://github.com/weakish/shattr)

## Contributing

1. Fork it ( https://github.com/weakish/cinch/fork )
2. Create your feature branch (`git checkout -b my-new-feature`)
3. Commit your changes (`git commit -am 'Add some feature'`)
4. Push to the branch (`git push origin my-new-feature`)
5. Create a new Pull Request

The coding style I use: https://mmap.page/coding-style/go/

## License

0BSD
