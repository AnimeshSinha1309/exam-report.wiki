# Basic Layout and Syntax

The file is laid out in segments demarcated by `\begin{}` and `\end{}`. These segments may be nested one within the other. There are some variables and options that can be specified and demarcations made using then, represented as `\specifier`.

## Segments of a File

The file must start with a segment called the *Preamble*. It will specify the format and dependencies of the file. This segment must exist for all files.

All the other segments are blocks containing questions of different types, one segment for each type.

# Specifiers

## Preamble Specifiers

* `\format{format_name}`: If the file is a question paper, assignment file, or what else.
* `\type{type_name}`: If it's a question paper, style file, or question bank.
* `\style{name of style file}`: A style file can be used to generate the formatting.
* `\template{name of template file}`: A template file can be used to specific question paper validation.


## General Specifier

* `\q`: useful for starting a new question

## Type-Specific Specifiers

All of these will also have a rendering on the final generated PDF/HTML.

Environment `{fill_in}`
* `\blank{answer}`: A blank to fill in, the answer of the blank is specified in the bracket.

Environment `{name_these}`
* `\count{number}`: The number of items to name.