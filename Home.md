+ SQLitePluginJavascript wiki

Some notes


[awh]

I'm still not quite sure on the correct approach for generation of SQL in javascript.

I now think that my initial idea of using handlebars.js was incorrect.

The amount of logic permitted is too small and causes too many work-arounds.
It seems better for the HTML templates, although even there, other options may be superior.

The native code parts of SQLEditor are slowly moving to a system of compassable blocks for generating SQL.
Essentially the syntax tree is built up in code and then formatting applied.

I think that this will probably be the best idea in the javascript side too eventually.

