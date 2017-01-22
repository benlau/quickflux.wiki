v1.1
====

New Features
------------

1. Non-singleton dispatcher is supported

2. Middleware - a mechanism to extend the functionality of dispatcher allowing for advanced asynchronous workflow and integration with visual component like FileDialog.

3. Store - A replacement of AppListener that could listen from non-singleton dispatcher, and distribute the action message to its child. It could avoid the over-complicated `waitFor` mechanism.  

New Components
-------------

1. Middlewares

2. Store

3. Object

Bug Fix
-------
https://bugreports.qt.io/browse/QTBUG-58133

Changes
-------