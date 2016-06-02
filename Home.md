Numbering
---------

Each paragraph ended by a **numbering-marker** will be numbered. The text preceding the **numbering-marker** can be used as a
**category** name. There can be an optional **description** enclosed in parentheses between the **category** and the
**numbering-marker**.

Thus the syntax for **automatic-numbering** is:

[[images/automatic-numbering.png]]

where:

* **category** is a significant text (i.e. `Exercise`)
* **description** is a optional description text enclosed in parentheses (i.e. `(This is the first exercise)`)
* **numbering-marker** is a special string mainly containing a `#` character (preceded by an optional **sectioning** part and
  followed by an optional **prefix** part and an optional **name** part). If there is a **prefix** part, the **category** is set to
  that **prefix** part.

When a new (**category**, **sectioning**) couple is parsed, a new counter is set to 1. This counter is used to number this paragraph
and all the paragraphs which use the same couple.

Thus:

~~~
Exercise #

Exercise #
~~~

will be rendered as

~~~
**Exercise 1**

**Exercise 2**
~~~

The optional description will be rendered at the end of the paragraph. Thus:

~~~
Exercise (This is the first exercise) #

Exercise (This is the second exercise) #
~~~

will be rendered as

~~~
**Exercise 1** *(This is the first exercise)*

**Exercise 2** *(This is the second exercise)*
~~~

The syntax for a **numbering-marker** is:

[[images/numbering-marker.png]]

The optional **sectioning** part is composed of a **hidden-sectioning** part and of a **visible-sectioning** part.

[[images/sectioning.png]]

The **hidden-sectioning** part is composed of an optional sequence of `-.` characters

[[images/hidden-sectioning.png]]

The **visible-sectioning** part is composed of an optional sequence of `+.` characters.

[[images/visible-sectioning.png]]

The **sectioning** part is used to

* reset the count number for a given **category** when the headers change.
* number the paragraphs.

Thus, if you use the **visible-sectioning** part:

~~~
First section
=============

Exercise +.#

Exercise +.#

Second section
==============

Exercise +.#

Exercise +.#
~~~

will be rendered as

~~~
First section
=============

**Exercise 1.1**

**Exercise 1.2**

Second section
==============

**Exercise 2.1**

**Exercise 2.2**
~~~

If you use the **hidden-sectioning** part, the header numbers are not shown. Thus:

~~~
First section
=============

Exercise -.#

Exercise -.#

Second section
==============

Exercise -.#

Exercise -.#
~~~

will be rendered as

~~~
First section
=============

**Exercise 1**

**Exercise 2**

Second section
==============

**Exercise 1**

**Exercise 2**
~~~

Note that the second section has reset the exercises' numbering that use the `-.` sectioning part.

If you use the **hidden-sectioning** part and the **visible-sectioning** part:

~~~
First section
=============

First sub-section
-----------------

Exercise -.+.#

Exercise -.+.#

Second sub-section
-----------------

Exercise -.+.#

Exercise -.+.#

Second section
==============

First sub-section
-----------------

Exercise -.+.#

Exercise -.+.#

Second sub-section
-----------------

Exercise -.+.#

Exercise -.+.#
~~~

will be rendered as:

~~~
First section
=============

First sub-section
-----------------

**Exercise 1.1**

**Exercise 1.2**

Second sub-section
------------------

**Exercise 2.1**

**Exercise 2.2**

Second section
==============

First sub-section
-----------------

**Exercise 1.1**

**Exercise 1.2**

Second sub-section
------------------

**Exercise 2.1**

**Exercise 2.2**
~~~

For the examples given above, the real rendering is more complex. The paragraphs are enclosed in a *HTML* `span` tag whose
identifier is constructed using the **category**, the **sectioning**, the **prefix** and the **name**. This can be used to
cross-refer these numbered paragraphs.

The last example is really rendered as:

~~~
First section
=============

First sub-section
-----------------

<span id="exercise:1.1.1" class="pandoc-numbering-text exercise">**Exercise 1.1**</span>

<span id="exercise:1.1.2" class="pandoc-numbering-text exercise">**Exercise 1.2**</span>

Second sub-section
------------------

<span id="exercise:1.2.1" class="pandoc-numbering-text exercise">**Exercise 2.1**</span>

<span id="exercise:1.2.2" class="pandoc-numbering-text exercise">**Exercise 2.2**</span>

Second section
==============

First sub-section
-----------------

<span id="exercise:2.1.1" class="pandoc-numbering-text exercise">**Exercise 1.1**</span>

<span id="exercise:2.1.2" class="pandoc-numbering-text exercise">**Exercise 1.2**</span>

Second sub-section
------------------

<span id="exercise:2.2.1" class="pandoc-numbering-text exercise">**Exercise 2.1**</span>

<span id="exercise:2.2.2" class="pandoc-numbering-text exercise">**Exercise 2.2**</span>
~~~

The **prefix** and **name** parts are composed of a letter followed by any number of letter, digit, `.` and `-` characters.

* If the optional **prefix** and **name** parts are present, the identifier of the `span` tag is set using the **prefix** and **name** parts.

    ~~~
    Section
    =======

    Subsection
    ----------

    Exercise -.+.#myprefix:myid
    ~~~

    will be rendered as

    ~~~
    Section
    =======

    Subsection
    ----------

    <span id="myprefix:myid" class="pandoc-numbering-text myprefix">**Exercise 1.1**</span>
    ~~~

* If the optional **prefix** part is present without the **name** part, the identifier of the `span` tag is set using the **prefix**
  part followed by the full numbering of the paragraph.

    ~~~
    Section
    =======

    Subsection
    ----------

    Exercise -.+.#myprefix:
    ~~~

    will be rendered as

    ~~~
    Section
    =======

    Subsection
    ----------

    <span id="myprefix:1.1.1" class="pandoc-numbering-text myprefix">**Exercise 1.1**</span>
    ~~~

* If the optional **name** part is present without the **prefix** part, the identifier of the `span` tag is constructed using the
  auto-identifier of the **category** followed by a `:` character and by the **name** part

    ~~~
    Section
    =======

    Subsection
    ----------

    Exercise -.+.#myid
    ~~~

    will be rendered as

    ~~~
    Section
    =======

    Subsection
    ----------

    <span id="exercise:myid" class="pandoc-numbering-text exercise">**Exercise 1.1**</span>
    ~~~

* If there is no **name** and **prefix** parts, the identifier of the `span` tag is constructed using the conversion of the **category** into an auto-identifier followed by a `:` character and by the full numbering of the paragraph (see preceding example). For the auto-identifier conversion:
   - all accents are removed
   - characters which are not a letter, a digit or a `-` character are replaced by a `-` character
   - all beginning characters which are not a letter are removed
   - all letters are converted to lowercase

Default **sectioning**
----------------------

If the **sectioning** part is empty, it is possible to use a default **sectioning** part defined in the meta-data block using the `sectioning`
key:

~~~
---
pandoc-numbering:
  - category: ex
    sectioning: -.+.
---
Section
=======

Subsection
----------

Exercise #ex:
~~~

will be rendered as

~~~
Section
=======

Subsection
----------

<span id="ex:1.1.1" class="pandoc-numbering-text ex">**Exercise 1.1**</span>
~~~

Referencing
-----------

The identifiers generated by the numbering step can be used anywhere in the text for cross-referencing:

* `[](#identifier "title")` the empty *text* is replaced by the complete numbered paragraph;
* `[text](#identifier "title")` the `#` characters are replaced by the complete numbered paragraph in the *text*;
* `@identifier` is a shortcut for `[#](#identifier)` if `pandoc-numbering: {cite-shortcut: true}` is in the meta-data block

In all cases, the `#` characters are replaced by the numbering in the *title*.

This filter can be efficiently combined with [pandoc-listof](https://github.com/chdemko/pandoc-listof).

Example
-------

Demonstration: Using [pandoc-numbering-sample.txt] as input gives output files in [pdf], [tex], [html], [epub] and other formats.

[pandoc-numbering-sample.txt]: https://raw.githubusercontent.com/wiki/chdemko/pandoc-numbering/images/pandoc-numbering-sample.txt
[pdf]: https://raw.githubusercontent.com/wiki/chdemko/pandoc-numbering/images/pandoc-numbering-sample.pdf
[tex]: https://raw.githubusercontent.com/wiki/chdemko/pandoc-numbering/images/pandoc-numbering-sample.tex
[html]: https://raw.githubusercontent.com/wiki/chdemko/pandoc-numbering/images/pandoc-numbering-sample.html
[epub]: https://raw.githubusercontent.com/wiki/chdemko/pandoc-numbering/images/pandoc-numbering-sample.epub

