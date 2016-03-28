Each paragraph ended by a **numbering-marker** will be numbered. The text preceding the **numbering-marker** is used as a **category** name. There can be an optional **description** enclosed in parentheses between the **category** and the **numbering-marker**.

Thus the syntax for automatic numbering is:

![Automatic numbering syntax](images/automatic-numbering.png)

where:

* **category** is a significant text (i.e. `Exercise`)
* **description** is a optional description text enclosed in parentheses (i.e. `(This is the first exercise)`)
* **numbering-marker** is a special string mainly containing a `#` character preceded by a optional **sectioning** part and followed by an optional **tag** part (i.e. `#`)

When a new (**category**, **sectioning**) couple is parsed, a new counter is to 1. This counter is used to number this paragraph and all the paragraphs which use the same couple.

Thus:

~~~markdown
Exercise #

Exercise #
~~~

will be rendered by

~~~markdown
**Exercise 1**

**Exercise 2**
~~~

The optional description will be rendered at the end of the paragraphs. Thus:

~~~markdown
Exercise (This is the first exercise) #

Exercise (This is the second exercise) #
~~~

will be rendered by

~~~markdown
**Exercise 1** *(This is the first exercise)*

**Exercise 2** *(This is the second exercise)*
~~~

The optional *sectioning* part is composed by an optional sequence of `_.` characters (the **hidden-sectioning**) and by a sequence of `#.` characters (the **visible-sectioning**). The **sectioning** part is used to

* reset the count number for a given **category** when the headers change.
* number the paragraphs.

Thus:

~~~markdown
First section
=============

Exercise #.#

Exercise #.#

Second section
==============

Exercise #.#

Exercise #.#
~~~

will be rendered by

~~~markdown
First section
=============

**Exercise 1.1**

**Exercise 1.2**

Second section
==============

**Exercise 2.1**

**Exercise 2.2**
~~~

If you use the **hidden-sectioning**, the header numbers are not shown. Thus:

~~~markdown
First section
=============

Exercise _.#

Exercise _.#

Second section
==============

Exercise _.#

Exercise _.#
~~~

will be rendered by

~~~markdown
First section
=============

**Exercise 1**

**Exercise 2**

Second section
==============

**Exercise 1**

**Exercise 2**
~~~

For the examples given above, the real rendering is more complex. The paragraphs are enclosed in a *HTML* `span`  tag whose identifier is constructed using the **category**, the **sectioning** and the **tag**.
