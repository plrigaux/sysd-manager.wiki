

# SysD Manager internationalization and localization (i18n and l10n) system

## Purpose
This page is to explain how to handle SysD Manager translations.

## Translation appraoch
SysD Manager uses [gettext](https://en.wikipedia.org/wiki/Gettext) for its i18n and l10n. It has a the message-as-key approach which has it's pros and  cons.

# Transtools

A tool have been created to help with translation. The following shows the most important ones to help translators

All options are explained in the helpj
```
cargo run -p transtools -- -h
```
## Extract translation keys

To extract translation keys form source code and generate a Portable Object Template (POT) file. This is needed **only** after code changes.

```
cargo run -p transtools -- extract
```
The command also generates the POTFILES file that contains the list of input files to look for to extract translatable strings.

_POT file serves as templates for creating new PO files._ 

## Generate missing po files or update them

After changes in the source code it's needed to update a po languages file. The following command helps you to perform that.


For a specific language 
```
cargo run -p transtools -- po --lang <LANG>
```

_Also useful for adding a new translated language_


To update all languages
```
cargo run -p transtools -- po --lang all
```

#### Notes

- To add a new translated language, first add the new language code, respecting `ll` or `ll_LL` format, in the `./po/LINGUAS` files.
- To test any translated languages, just set the environment variable like this: `export LANGUAGE=<language code>`

## Generate Template

To generate the language template.
The xgettext program extracts translatable strings from given input files.

```
cargo run -p transtools -- xgettext
```

_Normally a translator don't have to use this command. Use it only after you created or removed new source files_


