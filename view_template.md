Syntax | Description | Example | Rendering Result
----|----|----|----
{$varName} | echo a php var | &lt;p&gt;{$myVar}&lt;/p&gt; | &lt;p&gt;&lt;?= $myVar ?&gt;&lt;/p&gt; 
{% text_key} | echo a multi-language text label | &lt;p&gt;{% text_key}&lt;/p&gt; | &lt;p&gt;&lt;?= T('text_key') ?&gt;&lt;/p&gt; 