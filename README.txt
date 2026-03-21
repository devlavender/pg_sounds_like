pg_sounds_like
##############

1. ABOUT `pg_sounds_like`
=========================

pg_sounds_like is a postgresql module providing a common API for
phonetic matching in multiple languages, trying to provide a unified
way of comparing strings in a meta-phonetic way.

Instead of using different modules for different languages, each one
with different postgresql functions and such, pg_sounds_like provides a
comprehensive interface that will work for all supported languages at
once, and can be easily extended.

2. AUTHOR
=========

This software is a copyrighted software authored by:

- Agatha Isabelle Moreira Guedes

If you enjoy this software, consider sponsoring Agatha through GitHub
Sponsors.

3. LICENSE
==========

pg_sounds_like is a free software.

pg_sounds_like is licensed under the terms of the GNU Affero General
Public License (AGPL) version 3 or later with additional permissions.

The text of the AGPL license is available in the `LICENSE` file or at
its original address https://www.gnu.org/licenses/agpl-3.0.txt

The additional permissions are included in the `ADDITIONAL-PERMISSIONS`
file included with the source codes.

Both files are also available at our official repositories at
https://github.com/devlavender/pg_sounds_like and
https://gitlab.com/agautils/pg_sounds_like

3.1 What This License Means For You?
------------------------------------

We added the additional permissions to the AGPL to keep in mind the
freedoms we want to allow for this software. The following description
does not replace in any form the terms described in the `LICENSE` and
in the `ADDITIONAL-PERMISSIONS` files.

What we intend for each of the following groups is:

- If you are a developer or a software development company who wants to
improve and/or extend this software you can do it freely, as long as you
release the your modifications under the same terms.
- If you are an application developer who wants to use this software to
develop an application using it via i.e. SQL queries you can use it and
license your software under any terms you want.
- If you are a database distributor distributing PostgreSQL or any
PostgreSQL-compatible software you can freely bundle and load this
module into your database software as long as it keeps the original
PostgreSQL license or it's distributed under the terms of an open source
license (recognized by the OSI).
- If you are a database software user or administrator, you can freely
use this software and you are entitled to receive its source code by
whoever distributed the software to you, including cloud service
providers.
- If you are a Cloud/SaaS service provider you can offer this software
along with PostgreSQL or any database engine as long as you make the
source code available to your users. So if you modify this software, you
must release those modifications under the same terms of the AGPL.

We intended for the ADDITIONAL-PERMISSIONS to limit the AGPL's license
"contamination" of the entire ecosystem while keeping the strong
freedom protections of the AGPL license.