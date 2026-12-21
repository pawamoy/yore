# yore

yore package.

Manage legacy code with comments.

Classes:

- **`CommandCheck`** –

  Command to check Yore comments.
- **`CommandDiff`** –

  Command to diff Yore comments.
- **`CommandFix`** –

  Command to fix Yore comments.
- **`CommandMain`** –

  Command to manage legacy code in your code base with YORE comments.
- **`Config`** –

  Configuration for the insiders project.
- **`Unset`** –

  A sentinel value for unset configuration options.
- **`YoreComment`** –

  A Yore comment.

Functions:

- **`config_field`** –

  Create a dataclass field with a TOML key.
- **`get_pattern`** –

  Get the Yore comment pattern with a specific prefix.
- **`main`** –

  Run the main program.
- **`yield_buffer_comments`** –

  Yield all Yore comments in a buffer.
- **`yield_directory_comments`** –

  Yield all Yore comments in a directory.
- **`yield_file_comments`** –

  Yield all Yore comments in a file.
- **`yield_files`** –

  Yield all files in a directory.
- **`yield_path_comments`** –

  Yield all Yore comments in a file or directory.

Attributes:

- **`COMMENT_PATTERN`** (`str`) –

  The Yore comment pattern, as a regular expression.
- **`COMMENT_PREFIXES`** (`set[str]`) –

  The supported comment prefixes.
- **`DEFAULT_EXCLUDE`** –

  The default patterns to exclude when scanning directories.
- **`DEFAULT_PREFIX`** –

  The default prefix for Yore comments.
- **`DEFAULT_SERVICE_URLS`** (`dict[str, str]`) –

  Default API roots for providers that have a canonical public service.
- **`Scope`** –

  The scope of a comment.
- **`Versioned`** –

  The versioned projects supported by lifecycle comments.
- **`YoreKind`** –

  The supported kinds of Yore comments.
- **`lifecycle_dates`** (`dict[Versioned, _LazyDates]`) –

  The date providers for each supported versioned project.
- **`python_dates`** –

  A dictionary of Python versions and their Beginning/End of Life dates.
- **`rust_dates`** –

  A dictionary of Rust versions and their Beginning/End of Life dates.

## COMMENT\_PATTERN

```
COMMENT_PATTERN: str = f"\n    (?P<kind>(?P<lifecycle>{_LIFECYCLE_KIND_PATTERN})|{_OTHER_KIND_PATTERN})\\ (?(lifecycle)(?:(?P<versioned>{_VERSIONED_PATTERN})\\ )?)(?P<version>.+?):\\ (?:\n        remove\\ (?P<remove>block|file|line)\n        |\n        replace\\ (?P<replace>block|file|line)\\ with\\ (?:\n            line\\ (?P<line>\\d+)\n            |\n            lines\\ (?P<lines>[\\d, -]+)\n            |\n            `(?P<string>.+?)`\n        )\n        |\n        (?P<regex>regex-)?replace\\ `(?P<pattern1>.+?)`\\ with\\ `(?P<pattern2>.*?)`(?:\\ within\\ (?P<within>block|file|line)\\b)?(?!\\ within\\ )\n    )\n"
```

The Yore comment pattern, as a regular expression.

## COMMENT\_PREFIXES

```
COMMENT_PREFIXES: set[str] = {
    "\\#\\ ",
    "//\\ ",
    "--\\ ",
    ";",
    "%\\ ",
    "'\\ ?",
    "/\\*\\ ",
    "<!--\\ ",
    "\\{\\#-?\\ ",
    "\\(\\*\\ ",
}
```

The supported comment prefixes.

## DEFAULT\_EXCLUDE

```
DEFAULT_EXCLUDE = [".*", "__py*", "build", "dist", "target"]
```

The default patterns to exclude when scanning directories.

## DEFAULT\_PREFIX

```
DEFAULT_PREFIX = 'YORE'
```

The default prefix for Yore comments.

## DEFAULT\_SERVICE\_URLS

```
DEFAULT_SERVICE_URLS: dict[str, str] = {
    "forgejo": "https://codeberg.org/api/v1",
    "gitlab": "https://gitlab.com/api/v4",
}
```

Default API roots for providers that have a canonical public service.

## Scope

```
Scope = Literal['block', 'file', 'line']
```

The scope of a comment.

## Versioned

```
Versioned = Literal['python', 'rust']
```

The versioned projects supported by lifecycle comments.

## YoreKind

```
YoreKind = Literal[
    "bol",
    "bump",
    "eol",
    "fji",
    "fjp",
    "ghi",
    "ghp",
    "gli",
    "glm",
    "rdi",
    "rdp",
]
```

The supported kinds of Yore comments.

## lifecycle\_dates

```
lifecycle_dates: dict[Versioned, _LazyDates] = {
    "python": python_dates,
    "rust": rust_dates,
}
```

The date providers for each supported versioned project.

## python\_dates

```
python_dates = _LazyPythonDates()
```

A dictionary of Python versions and their Beginning/End of Life dates.

## rust\_dates

```
rust_dates = _LazyEndOfLifeDates('rust')
```

A dictionary of Rust versions and their Beginning/End of Life dates.

## CommandCheck

```
CommandCheck(
    *,
    gitlab_url: str | None = None,
    forgejo_url: str | None = None,
    paths: list[Path] = list(),
    bump: str | None = None,
    eol_within: timedelta | None = None,
    bol_within: timedelta | None = None,
    prefix: str = DEFAULT_PREFIX,
)
```

Bases: `_ServiceOptions`

Command to check Yore comments.

Methods:

- **`__call__`** –

  Check Yore comments.

Attributes:

- **`bol_within`** (`timedelta | None`) –

  The time delta to start checking before the Beginning of Life of an ecosystem version.
- **`bump`** (`str | None`) –

  The next version of your project.
- **`eol_within`** (`timedelta | None`) –

  The time delta to start checking before the End of Life of an ecosystem version.
- **`forgejo_url`** (`str | None`) –

  The Forgejo instance or API URL.
- **`gitlab_url`** (`str | None`) –

  The GitLab instance or API URL.
- **`paths`** (`list[Path]`) –

  Path to files or directories to check.
- **`prefix`** (`str`) –

  The prefix for Yore comments.

### bol\_within

```
bol_within: timedelta | None = None
```

The time delta to start checking before the Beginning of Life of an ecosystem version. It is provided in a human-readable format, like `2 weeks` or `1 month`. Spaces are optional, and the unit can be shortened to a single letter: `d` for days, `w` for weeks, `m` for months, and `y` for years.

### bump

```
bump: str | None = None
```

The next version of your project.

### eol\_within

```
eol_within: timedelta | None = None
```

The time delta to start checking before the End of Life of an ecosystem version. It is provided in a human-readable format, like `2 weeks` or `1 month`. Spaces are optional, and the unit can be shortened to a single letter: `d` for days, `w` for weeks, `m` for months, and `y` for years.

### forgejo\_url

```
forgejo_url: str | None = None
```

The Forgejo instance or API URL.

### gitlab\_url

```
gitlab_url: str | None = None
```

The GitLab instance or API URL.

### paths

```
paths: list[Path] = field(default_factory=list)
```

Path to files or directories to check.

### prefix

```
prefix: str = DEFAULT_PREFIX
```

The prefix for Yore comments.

### \_\_call\_\_

```
__call__() -> int
```

Check Yore comments.

## CommandDiff

```
CommandDiff(
    *,
    gitlab_url: str | None = None,
    forgejo_url: str | None = None,
    paths: list[Path] = list(),
    bump: str | None = None,
    eol_within: timedelta | None = None,
    bol_within: timedelta | None = None,
    highlight: str | None = None,
    prefix: str = DEFAULT_PREFIX,
)
```

Bases: `_ServiceOptions`

Command to diff Yore comments.

Methods:

- **`__call__`** –

  Diff Yore comments.

Attributes:

- **`bol_within`** (`timedelta | None`) –

  The time delta to start diffing before the Beginning of Life of an ecosystem version.
- **`bump`** (`str | None`) –

  The next version of your project.
- **`eol_within`** (`timedelta | None`) –

  The time delta to start diffing before the End of Life of an ecosystem version.
- **`forgejo_url`** (`str | None`) –

  The Forgejo instance or API URL.
- **`gitlab_url`** (`str | None`) –

  The GitLab instance or API URL.
- **`highlight`** (`str | None`) –

  The command to highlight diffs.
- **`paths`** (`list[Path]`) –

  Path to files or directories to diff.
- **`prefix`** (`str`) –

  The prefix for Yore comments.

### bol\_within

```
bol_within: timedelta | None = None
```

The time delta to start diffing before the Beginning of Life of an ecosystem version. It is provided in a human-readable format, like `2 weeks` or `1 month`. Spaces are optional, and the unit can be shortened to a single letter: `d` for days, `w` for weeks, `m` for months, and `y` for years.

### bump

```
bump: str | None = None
```

The next version of your project.

### eol\_within

```
eol_within: timedelta | None = None
```

The time delta to start diffing before the End of Life of an ecosystem version. It is provided in a human-readable format, like `2 weeks` or `1 month`. Spaces are optional, and the unit can be shortened to a single letter: `d` for days, `w` for weeks, `m` for months, and `y` for years.

### forgejo\_url

```
forgejo_url: str | None = None
```

The Forgejo instance or API URL.

### gitlab\_url

```
gitlab_url: str | None = None
```

The GitLab instance or API URL.

### highlight

```
highlight: str | None = None
```

The command to highlight diffs.

### paths

```
paths: list[Path] = field(default_factory=list)
```

Path to files or directories to diff.

### prefix

```
prefix: str = DEFAULT_PREFIX
```

The prefix for Yore comments.

### \_\_call\_\_

```
__call__() -> int
```

Diff Yore comments.

## CommandFix

```
CommandFix(
    *,
    gitlab_url: str | None = None,
    forgejo_url: str | None = None,
    paths: list[Path] = list(),
    bump: str | None = None,
    eol_within: timedelta | None = None,
    bol_within: timedelta | None = None,
    prefix: str = DEFAULT_PREFIX,
)
```

Bases: `_ServiceOptions`

Command to fix Yore comments.

Methods:

- **`__call__`** –

  Fix Yore comments.

Attributes:

- **`bol_within`** (`timedelta | None`) –

  The time delta to start fixing before the Beginning of Life of an ecosystem version.
- **`bump`** (`str | None`) –

  The next version of your project.
- **`eol_within`** (`timedelta | None`) –

  The time delta to start fixing before the End of Life of an ecosystem version.
- **`forgejo_url`** (`str | None`) –

  The Forgejo instance or API URL.
- **`gitlab_url`** (`str | None`) –

  The GitLab instance or API URL.
- **`paths`** (`list[Path]`) –

  Path to files or directories to fix.
- **`prefix`** (`str`) –

  The prefix for Yore comments.

### bol\_within

```
bol_within: timedelta | None = None
```

The time delta to start fixing before the Beginning of Life of an ecosystem version. It is provided in a human-readable format, like `2 weeks` or `1 month`. Spaces are optional, and the unit can be shortened to a single letter: `d` for days, `w` for weeks, `m` for months, and `y` for years.

### bump

```
bump: str | None = None
```

The next version of your project.

### eol\_within

```
eol_within: timedelta | None = None
```

The time delta to start fixing before the End of Life of an ecosystem version. It is provided in a human-readable format, like `2 weeks` or `1 month`. Spaces are optional, and the unit can be shortened to a single letter: `d` for days, `w` for weeks, `m` for months, and `y` for years.

### forgejo\_url

```
forgejo_url: str | None = None
```

The Forgejo instance or API URL.

### gitlab\_url

```
gitlab_url: str | None = None
```

The GitLab instance or API URL.

### paths

```
paths: list[Path] = field(default_factory=list)
```

Path to files or directories to fix.

### prefix

```
prefix: str = DEFAULT_PREFIX
```

The prefix for Yore comments.

### \_\_call\_\_

```
__call__() -> int
```

Fix Yore comments.

## CommandMain

```
CommandMain(
    *,
    subcommand: Subcommands[
        CommandCheck | CommandDiff | CommandFix
    ],
    config: Config = _load_config(),
    version: bool = False,
    debug_info: bool = False,
)
```

Command to manage legacy code in your code base with YORE comments.

Attributes:

- **`config`** (`Config`) –

  Path to the configuration file.
- **`debug_info`** (`bool`) –

  Print debug information.
- **`subcommand`** (`Subcommands[CommandCheck | CommandDiff | CommandFix]`) –

  The selected subcommand.
- **`version`** (`bool`) –

  Version CLI option.

### config

```
config: Config = field(default_factory=_load_config)
```

Path to the configuration file.

### debug\_info

```
debug_info: bool = False
```

Print debug information.

### subcommand

```
subcommand: Subcommands[
    CommandCheck | CommandDiff | CommandFix
]
```

The selected subcommand.

### version

```
version: bool = False
```

Version CLI option.

## Config

```
Config(
    *,
    prefix: list[str] | Unset = config_field("prefix"),
    diff_highlight: str | Unset = config_field(
        "diff.highlight"
    ),
    gitlab_url: str | Unset = config_field("gitlab.url"),
    forgejo_url: str | Unset = config_field("forgejo.url"),
)
```

Configuration for the insiders project.

Methods:

- **`from_data`** –

  Load configuration from data.
- **`from_default_locations`** –

  Load configuration from the default locations.
- **`from_file`** –

  Load configuration from a file.
- **`from_pyproject`** –

  Load configuration from pyproject.toml.

Attributes:

- **`diff_highlight`** (`str | Unset`) –

  The command to highlight diffs.
- **`forgejo_url`** (`str | Unset`) –

  The Forgejo instance or API URL.
- **`gitlab_url`** (`str | Unset`) –

  The GitLab instance or API URL.
- **`prefix`** (`list[str] | Unset`) –

  The prefix for Yore comments.

### diff\_highlight

```
diff_highlight: str | Unset = config_field("diff.highlight")
```

The command to highlight diffs.

### forgejo\_url

```
forgejo_url: str | Unset = config_field('forgejo.url')
```

The Forgejo instance or API URL.

### gitlab\_url

```
gitlab_url: str | Unset = config_field('gitlab.url')
```

The GitLab instance or API URL.

### prefix

```
prefix: list[str] | Unset = config_field('prefix')
```

The prefix for Yore comments.

### from\_data

```
from_data(data: Mapping[str, Any]) -> Config
```

Load configuration from data.

Parameters:

- #### **`data`**

  (`Mapping[str, Any]`) –

  Data to load configuration from.

Returns:

- `Config` –

  Loaded configuration.

### from\_default\_locations

```
from_default_locations() -> Config
```

Load configuration from the default locations.

Returns:

- `Config` –

  Loaded configuration.

### from\_file

```
from_file(path: str | Path) -> Config
```

Load configuration from a file.

Parameters:

- #### **`path`**

  (`str | Path`) –

  Path to the configuration file.

Returns:

- `Config` –

  Loaded configuration.

### from\_pyproject

```
from_pyproject(path: str | Path) -> Config
```

Load configuration from pyproject.toml.

Parameters:

- #### **`path`**

  (`str | Path`) –

  Path to the pyproject.toml file.

Returns:

- `Config` –

  Loaded configuration.

## Unset

```
Unset(key: str, transform: str | None = None)
```

A sentinel value for unset configuration options.

Parameters:

- ### **`key`**

  (`str`) –

  TOML key.
- ### **`transform`**

  (`str | None`, default: `None` ) –

  Name of the method to call to transform the config value.

Methods:

- **`__bool__`** –

  An unset value always evaluates to False.

Attributes:

- **`key`** (`str`) –

  TOML key.
- **`name`** (`str`) –

  Transformed key name.
- **`transform`** (`str | None`) –

  Name of the method to call to transform the config value.

### key

```
key: str = key
```

TOML key.

### name

```
name: str = key.replace('-', '_').replace('.', '_')
```

Transformed key name.

### transform

```
transform: str | None = transform
```

Name of the method to call to transform the config value.

### \_\_bool\_\_

```
__bool__() -> bool
```

An unset value always evaluates to False.

## YoreComment

```
YoreComment(
    *,
    file: Path,
    lineno: int,
    raw: str,
    prefix: str,
    suffix: str,
    kind: YoreKind,
    version: str,
    versioned: Versioned = "python",
    remove: Scope | None = None,
    replace: Scope | None = None,
    line: int | None = None,
    lines: list[int] | None = None,
    string: str | None = None,
    regex: bool = False,
    pattern1: str | None = None,
    pattern2: str | None = None,
    within: Scope | None = None,
)
```

A Yore comment.

Methods:

- **`check`** –

  Check the comment.
- **`fix`** –

  Fix the comment and code below it.

Attributes:

- **`bol`** (`date`) –

  The Beginning of Life date for the versioned project.
- **`comment`** (`str`) –

  The comment without the prefix.
- **`eol`** (`date | None`) –

  The End of Life date for the versioned project.
- **`file`** (`Path`) –

  The file containing comment.
- **`is_bol`** (`bool`) –

  Whether the comment is a Beginning of Life comment.
- **`is_bump`** (`bool`) –

  Whether the comment is a bump comment.
- **`is_eol`** (`bool`) –

  Whether the comment is an End of Life comment.
- **`is_ghi`** (`bool`) –

  Whether the comment is a GitHub issue comment.
- **`is_ghp`** (`bool`) –

  Whether the comment is a GitHub pull request comment.
- **`is_rdi`** (`bool`) –

  Whether the comment is a Radicle issue comment.
- **`is_rdp`** (`bool`) –

  Whether the comment is a Radicle patch comment.
- **`is_service_item`** (`bool`) –

  Whether the comment targets another supported work-item service.
- **`kind`** (`YoreKind`) –

  The kind of comment.
- **`line`** (`int | None`) –

  The line to replace.
- **`lineno`** (`int`) –

  The line number of the comment.
- **`lines`** (`list[int] | None`) –

  The lines to replace.
- **`pattern1`** (`str | None`) –

  The pattern to replace.
- **`pattern2`** (`str | None`) –

  The replacement pattern.
- **`prefix`** (`str`) –

  The prefix of the comment.
- **`raw`** (`str`) –

  The raw comment.
- **`regex`** (`bool`) –

  Whether to use regex for replacement.
- **`remove`** (`Scope | None`) –

  The removal scope.
- **`replace`** (`Scope | None`) –

  The replacement scope.
- **`string`** (`str | None`) –

  The string to replace.
- **`suffix`** (`str`) –

  The suffix of the comment.
- **`version`** (`str`) –

  The lifecycle/bump version or external work-item reference.
- **`versioned`** (`Versioned`) –

  The versioned project for BOL/EOL comments.
- **`within`** (`Scope | None`) –

  The scope to replace within, defaulting to line for text replacement.

### bol

```
bol: date
```

The Beginning of Life date for the versioned project.

### comment

```
comment: str
```

The comment without the prefix.

### eol

```
eol: date | None
```

The End of Life date for the versioned project.

### file

```
file: Path
```

The file containing comment.

### is\_bol

```
is_bol: bool
```

Whether the comment is a Beginning of Life comment.

### is\_bump

```
is_bump: bool
```

Whether the comment is a bump comment.

### is\_eol

```
is_eol: bool
```

Whether the comment is an End of Life comment.

### is\_ghi

```
is_ghi: bool
```

Whether the comment is a GitHub issue comment.

### is\_ghp

```
is_ghp: bool
```

Whether the comment is a GitHub pull request comment.

### is\_rdi

```
is_rdi: bool
```

Whether the comment is a Radicle issue comment.

### is\_rdp

```
is_rdp: bool
```

Whether the comment is a Radicle patch comment.

### is\_service\_item

```
is_service_item: bool
```

Whether the comment targets another supported work-item service.

### kind

```
kind: YoreKind
```

The kind of comment.

### line

```
line: int | None = None
```

The line to replace.

### lineno

```
lineno: int
```

The line number of the comment.

### lines

```
lines: list[int] | None = None
```

The lines to replace.

### pattern1

```
pattern1: str | None = None
```

The pattern to replace.

### pattern2

```
pattern2: str | None = None
```

The replacement pattern.

### prefix

```
prefix: str
```

The prefix of the comment.

### raw

```
raw: str
```

The raw comment.

### regex

```
regex: bool = False
```

Whether to use regex for replacement.

### remove

```
remove: Scope | None = None
```

The removal scope.

### replace

```
replace: Scope | None = None
```

The replacement scope.

### string

```
string: str | None = None
```

The string to replace.

### suffix

```
suffix: str
```

The suffix of the comment.

### version

```
version: str
```

The lifecycle/bump version or external work-item reference.

### versioned

```
versioned: Versioned = 'python'
```

The versioned project for BOL/EOL comments.

### within

```
within: Scope | None = None
```

The scope to replace within, defaulting to line for text replacement.

### check

```
check(
    *,
    bump: str | None = None,
    eol_within: timedelta | None = None,
    bol_within: timedelta | None = None,
    service_urls: Mapping[str, str] | None = None,
) -> bool
```

Check the comment.

Parameters:

- #### **`bump`**

  (`str | None`, default: `None` ) –

  The next version of the project.
- #### **`eol_within`**

  (`timedelta | None`, default: `None` ) –

  The time delta to start warning before the End of Life of a versioned project.
- #### **`bol_within`**

  (`timedelta | None`, default: `None` ) –

  The time delta to start warning before the Beginning of Life of a versioned project.
- #### **`service_urls`**

  (`Mapping[str, str] | None`, default: `None` ) –

  Optional API URL overrides keyed by service name.

Returns:

- `bool` –

  True when there is nothing to do, False otherwise.

### fix

```
fix(
    buffer: list[str] | None = None,
    *,
    bump: str | None = None,
    eol_within: timedelta | None = None,
    bol_within: timedelta | None = None,
    service_urls: Mapping[str, str] | None = None,
) -> bool
```

Fix the comment and code below it.

Parameters:

- #### **`buffer`**

  (`list[str] | None`, default: `None` ) –

  The buffer to fix. If not provided, read from and write to the file.
- #### **`bump`**

  (`str | None`, default: `None` ) –

  The next version of the project.
- #### **`eol_within`**

  (`timedelta | None`, default: `None` ) –

  The time delta to start fixing before the End of Life of a versioned project.
- #### **`bol_within`**

  (`timedelta | None`, default: `None` ) –

  The time delta to start fixing before the Beginning of Life of a versioned project.
- #### **`service_urls`**

  (`Mapping[str, str] | None`, default: `None` ) –

  Optional API URL overrides keyed by service name.

Returns:

- `bool` –

  Whether the comment was fixed.

## config\_field

```
config_field(
    key: str, transform: str | None = None
) -> Unset
```

Create a dataclass field with a TOML key.

Parameters:

- ### **`key`**

  (`str`) –

  Key within the config file.
- ### **`transform`**

  (`str | None`, default: `None` ) –

  Name of transformation method to apply.

Returns:

- `Unset` –

  Configuration field.

## get\_pattern

```
get_pattern(prefix: str = DEFAULT_PREFIX) -> Pattern
```

Get the Yore comment pattern with a specific prefix.

Parameters:

- ### **`prefix`**

  (`str`, default: `DEFAULT_PREFIX` ) –

  The prefix to use in the pattern.

Returns:

- `Pattern` –

  The Yore comment pattern.

## main

```
main(args: list[str] | None = None) -> int
```

Run the main program.

This function is executed when you type `yore` or `python -m yore`.

Parameters:

- ### **`args`**

  (`list[str] | None`, default: `None` ) –

  Arguments passed from the command line.

Returns:

- `int` –

  An exit code.

## yield\_buffer\_comments

```
yield_buffer_comments(
    file: Path,
    lines: list[str],
    *,
    prefix: str = DEFAULT_PREFIX,
) -> Iterator[YoreComment]
```

Yield all Yore comments in a buffer.

Parameters:

- ### **`file`**

  (`Path`) –

  The file to check.
- ### **`lines`**

  (`list[str]`) –

  The buffer to check (pre-read lines).
- ### **`prefix`**

  (`str`, default: `DEFAULT_PREFIX` ) –

  The prefix to look for in the comments.

Yields:

- `YoreComment` –

  Yore comments.

## yield\_directory\_comments

```
yield_directory_comments(
    directory: Path, *, prefix: str = DEFAULT_PREFIX
) -> Iterator[YoreComment]
```

Yield all Yore comments in a directory.

Parameters:

- ### **`directory`**

  (`Path`) –

  The directory to check.
- ### **`prefix`**

  (`str`, default: `DEFAULT_PREFIX` ) –

  The prefix to look for in the comments.

Yields:

- `YoreComment` –

  Yore comments.

## yield\_file\_comments

```
yield_file_comments(
    file: Path, *, prefix: str = DEFAULT_PREFIX
) -> Iterator[YoreComment]
```

Yield all Yore comments in a file.

Parameters:

- ### **`file`**

  (`Path`) –

  The file to check.
- ### **`prefix`**

  (`str`, default: `DEFAULT_PREFIX` ) –

  The prefix to look for in the comments.

Yields:

- `YoreComment` –

  Yore comments.

## yield\_files

```
yield_files(
    directory: Path, exclude: list[str] | None = None
) -> Iterator[Path]
```

Yield all files in a directory.

## yield\_path\_comments

```
yield_path_comments(
    path: Path, *, prefix: str = DEFAULT_PREFIX
) -> Iterator[YoreComment]
```

Yield all Yore comments in a file or directory.

Parameters:

- ### **`path`**

  (`Path`) –

  The file or directory to check.
- ### **`prefix`**

  (`str`, default: `DEFAULT_PREFIX` ) –

  The prefix to look for in the comments.

Yields:

- `YoreComment` –

  Yore comments.
