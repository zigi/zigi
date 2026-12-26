<div align="center">
  <img src="https://user-images.githubusercontent.com/117615/69496216-051d1580-0ed0-11ea-9ea5-cf0d9153482c.png" alt="zigi logo">
</div>

# zigi

**zigi** is the z/OS ISPF Git interface. It lets experienced ISPF users work
with Git repositories and z/OS data sets while continuing to use familiar
ISPF panels rather than a full Unix shell workflow.

With zigi, you can create or clone repositories, manage files and data
sets, view changes, create commits and branches, and interact with remote
Git repositories from z/OS.

## Documentation

- [zigi Wiki](https://github.com/zigi/zigi/wiki)
- [User Guide and publications](https://github.com/lbdyck/pubs)
- [Report an issue](https://github.com/zigi/zigi/issues)

## Prerequisites

Before installing zigi:

- Have an ISPF environment with access to TSO and z/OS Unix System Services
  (OMVS).
- Install a supported Git port for z/OS.
- Configure Git so it is available in the OMVS `PATH`.
- Have access to Git hosting credentials, or an SSH key if you use SSH
  remotes.
- Ensure you are authorized to allocate the z/OS data sets used by zigi.

zigi can use Git supplied by one of these sources:

1. [Rocket Software Git for z/OS](#rocket-software-git)
2. [z/OS Open Tools](#zos-open-tools)
3. [IBM Open Enterprise Foundation for z/OS](#ibm-open-enterprise-foundation)

## Installing Git

### Rocket Software Git

1. Create an account at [Rocket Software](https://www.rocketsoftware.com/)
   and install its mainframe package manager and Git dependencies.
2. Download Git, Bash, gzip, Perl, and the
   [simplified z/OS installer](https://gist.github.com/wizardofzos/897b243d4cbe9fbc471ec1396fbbe174)
   to the same OMVS directory.
3. Run the installer and confirm that Git is available.
4. Add the Rocket Software environment settings to `/etc/profile`.

   ```sh
   git --version
   ```

### z/OS Open Tools

The [z/OS Open Tools](https://zopen.community/) project provides a `zopen`
package manager and a port of Git.

1. Install `zopen` and locate its `zopen-config` script in the
   `mountpoint/etc` directory.
2. Initialize z/OS Open Tools:

   ```sh
   . /path/to/mountpoint/etc/zopen-config
   ```

3. Install Git:

   ```sh
   zopen install git
   ```

4. Add the `zopen-config` initialization to `/etc/profile`.

If the z/OS Open Tools installation directory is moved or remounted, update
`ZOPEN_ROOTFS` in `zopen-config` to point to the new installation root.

#### Configure zigi for z/OS Open Tools

zigi uses the REXX `bpxwunix` interface, which does not run shell scripts
that set up environment variables for it. If zigi cannot find Git, start zigi
and enter:

```text
gitenv
```

Alternatively, use the `ZIGI /envr` command. Enter the full path to
`zopen-config`, for example:

```text
/isv/zopen/etc/zopen-config
```

zigi asks for this environment file when it is started and cannot detect Git
on the OMVS path.

### IBM Open Enterprise Foundation

IBM Open Enterprise Foundation for z/OS provides a collection of natively
enabled open-source UNIX tools. It is included with eligible IBM z/OS
Service and Support.

For installation instructions and current product information, use:

- [IBM documentation](https://www.ibm.com/docs/en/oefzos)
- [IBM Open Enterprise Foundation for z/OS](https://www.ibm.com/products/open-enterprise-foundation-zos)

Available offering codes include:

- IBM Open Enterprise Foundation for z/OS 1.1 (5655-OEF)
- IBM Open Enterprise Foundation for z/OS Subscription and Support
  (5655-EFS)

## Installing zigi

If zigi was installed from an XMIT file or CBT Tape file 997, the zigi
data sets are already created. Otherwise, clone the repository and run the
installer from OMVS:

```sh
git clone https://github.com/zigi/zigi.git
cd zigi
./zginstall.rex
```

The installer prompts for a high-level qualifier and creates the zigi PDS and
PDSE data sets. It can also be run from TSO OMVS or another shell.

> [!NOTE]
> A repository downloaded as a ZIP file may not preserve all z/OS file
> attributes. `zginstall.rex` detects this and uses `zgcvtenc.awk` to convert
> affected files to IBM-1047 before creating the z/OS data sets.

After installation, start zigi with:

```rexx
EX 'hlq.ZIGI.EXEC(ZIGI)'
```

Replace `hlq` with the high-level qualifier supplied to the installer.

## Getting started

1. Start zigi with `EX 'hlq.ZIGI.EXEC(ZIGI)'` from TSO.
2. At the initial panel, select or accept the SSH key type and generate the
   z/OS Unix SSH key if needed.
3. Copy the generated **public** key into the SSH settings of your Git
   hosting account.
4. Clone an existing repository using its SSH URL, or create a new repository
   from the zigi panels.
5. Use zigi to copy the selected z/OS data sets into the repository, then
   review, commit, and push the changes.

Never publish the private SSH key. Use F1 for the ISPF tutorial and context
help while working in the dialog.

## Suggested copy tool

zigi uses the z/OS `cp` command to copy data sets and PDS members between
z/OS and OMVS. `cp` can be slow for PDS directories with many members.

[Dovetail Technologies Co:Z Toolkit](https://coztoolkit.com/downloads/coz/index.html)
provides `getpds` and `putpds`, faster alternatives for copying PDS content.
Co:Z is free for qualifying users, with support contracts available.
Review the applicable license terms before installing it.

## Batch operations

The `ZGBATCH` member in `ZIGI.SAMPLES` demonstrates how to automate common
Git operations from a batch job or REXX process. Use it as a starting point
for repository-specific automation.

## Troubleshooting

### Certificate or SSL issuer errors

For an error such as `SSL certificate problem: unable to get local issuer`,
configure Git with a trusted CA bundle:

```sh
git config --global http.sslCAInfo /path/to/ca-bundle.pem
```

Ask the system administrator or Git hosting provider for the correct
certificate or bundle. Do not disable SSL verification.

### Text corruption when copying files

ISPF panels and other attribute-sensitive text may become corrupted when
copied from z/OS to OMVS if they contain:

- Carriage return (CR): `x'0D'`
- New line (NL): `x'15'`
- Line feed (LF): `x'25'`

Configure these data sets or PDS members as binary elements in the Git
repository to avoid text conversion.

## Contributing

Contributions are welcome. This includes bug fixes, feature requests,
documentation improvements, and test improvements.

Before submitting a change:

1. Review open issues and pull requests.
2. Keep changes focused and describe the z/OS behavior affected.
3. Include setup or reproduction details for bugs.
4. Add or update documentation alongside user-visible changes.

## License

zigi is licensed under the
[GNU General Public License v3](https://www.gnu.org/licenses/gpl-3.0.html).
See [ZIGI.GPLLIC](ZIGI.GPLLIC) for the license text.
