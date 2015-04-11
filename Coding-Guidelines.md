# Coding Style

TODO

# Adding new files

Newly added files must contain the correct Copyright and License header comment:
```
/*
 * Copyright (C) 2007-2010 Júlio Vilmar Gesser.
 * Copyright (C) 2011, 2013-2015 The JavaParser Team.
 *
 * This file is part of JavaParser.
 *
 * JavaParser is free software: you can redistribute it and/or modify
 * it under the terms of the GNU Lesser General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * JavaParser is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU Lesser General Public License for more details.
 *
 * You should have received a copy of the GNU Lesser General Public License
 * along with JavaParser.  If not, see <http://www.gnu.org/licenses/>.
 */

```
**WARNING:** Notice that there is an empty line between the Copyright and License comment and the package declaration.

To configure your IDE to automatically add the header see the [IDE Settings](https://github.com/javaparser/javaparser/wiki/Coding-Guidelines#ide-settings) section below.

# IDE Settings

## IDEA

### Code Style

Copy `dev-files/JavaParser-idea.xml` to `.IdeaIC14/config/codestyles/` and select it in 'Settings > Editor > Code Style'.

In 'Settings > Editor > General':
* Other
  * Strip trailing spaces on Save: 'Modified Lines'
    * [y] Ensure line feed at file end on Save

### Copyright and License

Go to 'Settings > Editor > Copyright > Copyright Profiles'. Click the '+' button to add a 'JavaParser' profile with the following text:
```
Copyright (C) 2007-2010 Júlio Vilmar Gesser.
Copyright (C) 2011, 2013-2015 The JavaParser Team.

This file is part of JavaParser.

JavaParser is free software: you can redistribute it and/or modify
it under the terms of the GNU Lesser General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

JavaParser is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Lesser General Public License for more details.

You should have received a copy of the GNU Lesser General Public License
along with JavaParser.  If not, see <http://www.gnu.org/licenses/>.
```

Then go up to 'Settings > Editor > Copyright' and select 'JavaParser' as the 'Default project copyright' (this applies to the current project).

## Eclipse

### Code Style

Import formatter settings dev-files/JavaParser-eclipse.xml

In 'Preferences > Java> Editor > Save Actions' select items as follows:
* [y] Perform the selected actions on save
  * [y] Format source code
    * [n] Format all lines
    * [y] Format edited lines

### Copyright and License

TODO
