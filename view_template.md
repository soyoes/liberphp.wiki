Syntax | Description | Example | Rendering Result
----|----|----|----
{$varName} | echo a php var | &lt;p&gt;{$myVar}&lt;/p&gt; | &lt;p&gt;&lt;?= $myVar ?&gt;&lt;/p&gt; 
{% text_key} | echo a multi-language text label | &lt;p&gt;{% text_key}&lt;/p&gt; | &lt;p&gt;&lt;?= T('text_key'); ?&gt;&lt;/p&gt; 
{if}<br>{elseif}<br>{else} | php if-else | {if $var==1}<br>1<br>{elseif $var==2}<br>2<br>{else}<br>3<br>{/if} | &lt;?php if($var==1) { &gt;<br>1<br>&lt;?php }elseif($var==2) { &gt;<br>2<br>&lt;?php } else { &gt;<br>3<br>&lt;?php } &gt;