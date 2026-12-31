..
   SPDX-License-Identifier: AGPL-3.0-or-later

   -------------------------------------------------------
   Copyright © 2024, 2025, 2026, 2027
               Pellegrino Prevete

   All rights reserved
   -------------------------------------------------------

   This program is free software: you can redistribute it
   and/or modify it under the terms of the
   GNU Affero General Public License as published by
   the Free Software Foundation, either version 3 of the
   License, or (at your option) any later version.

   This program is distributed in the hope that it will
   be useful, but WITHOUT ANY WARRANTY; without even the
   implied warranty of MERCHANTABILITY or FITNESS FOR A
   PARTICULAR PURPOSE.
   See the GNU Affero General Public License
   for more details.

   You should have received a copy of the
   GNU Affero General Public License
   along with this program.
   If not, see <https://www.gnu.org/licenses/>.

.. role:: man(strong)
.. role:: command(strong)

===============
picstitch
===============

-----------------------------------------
Stitches pictures together
-----------------------------------------
:Version: picstitch |version|
:Manual section: 1


Synopsis
========

:command:`picstitch` *[option]* *output-file* *[input-file]*


Description
===========

Stitches contiguous or overlapping pictures together.


Arguments
==========

* *output-file*

  The path of the resulting stitched picture.


* *input-file*

  The files to stitch together.
  tehy 

  Box left upper vertex y position.


Options
========

-c, --color,

  Display color output.


-h, --help,

  Display help message.


-v, --verbose
     
  Enable verbose output.


Bugs
====

https://github.com/themartiancompany/media-tools/-/issues

Copyright
=========

Copyright Pellegrino Prevete. AGPL-3.0.

See also
========

* :man:`audiopic2vid`, :man:`mkslideshow`

  Creates slideshow with sound.


* :man:`audioverlap`

  Overlays audio media files.


* :man:`crop`

  Crop videos.


* :man:`hflip`

  Horizontally flips a media file.


* :man:`mediaclip`

  Cuts media files.


* :man:`mediasplit`

  Splits media files.


* :man:`mkmedia`

  Combines an audio and video file.


* :man:`mktimepad`

  Adds a black time padding to a media file.


* :man:`subadd`

  Adds subtitles to a video file.


* :man: `txt2pic`

  Converts text to a picture.


* :man: `volumechange`

  Changes volume of a media file.


* :man: `ytclip`

  Cuts clips from video URL parsed by
  the yt-dlp program (downloader for
  popular video platforms like YouTube).

.. include:: variables.rst
