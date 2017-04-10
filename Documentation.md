
<h2>MDX Script Injection v.3.7</h2>
<h3>How to use MDX Script Injection</h3>
<ol>
<li>Add&nbsp; &lt;MDXInjection/&gt; tags as <font color="#ff0000"><strong>comment</strong></font>&nbsp; between block comment mark like
<strong><font color="#4bacc6">/*…*/ </font></strong>in the calculation script of the cube.
</li><li>Deploy SSAS solution onto Analysis Server. </li><li>Process the cube, in minimal run one structure process. </li><li>Open comandline and execute mdc.CubeManager.exe with parameter.</li></ol>
<h3>Comandline Syntax</h3>
<p>mdc.CubeManager.exe</p>
<p>/Server:&nbsp; &lt;string&gt;&nbsp;&nbsp;&nbsp;&nbsp; server\instance name (short form /Ser)<br>
/Catalog: &lt;string&gt;&nbsp;&nbsp;&nbsp;&nbsp; catalog name (short form /Cat)<br>
/Cube:&nbsp;&nbsp;&nbsp; &lt;string&gt;&nbsp;&nbsp;&nbsp;&nbsp; cube name (short form /Cu)</p>
<h3>Element</h3>
<ul>
<li><a href="https://mdxscriptinjection.codeplex.com/wikipage?title=MDXInjection%20">MDXInjection</a>
<ul>
<li><a title="InjectionDefinition" href="https://mdxscriptinjection.codeplex.com/wikipage?title=InjectionDefinition%20Element">InjectionDefinition</a>
<ul>
<li><a title="ProcessStatus" href="https://mdxscriptinjection.codeplex.com/wikipage?title=ProcessStatus%20Element">ProcessStatus</a>
</li><li><a href="https://mdxscriptinjection.codeplex.com/wikipage?title=ConnectionString%20Element">ConnectionString</a>
</li><li><a href="https://mdxscriptinjection.codeplex.com/wikipage?title=QueryCommand%20Element">QueryCommand</a>
</li><li><a href="https://mdxscriptinjection.codeplex.com/wikipage?title=DelimiterString%20Element">DelimiterString</a>
</li><li><a href="https://mdxscriptinjection.codeplex.com/wikipage?title=RowItemStringFormat%20Element">RowItemStringFormat</a>
</li><li><a href="https://mdxscriptinjection.codeplex.com/wikipage?title=LastHandling%20Element">LastHandling</a>
</li><li><a href="https://mdxscriptinjection.codeplex.com/wikipage?title=StatusMessage%20Element">StatusMessage</a></li></ul>
</li></ul>
</li><li><a href="https://mdxscriptinjection.codeplex.com/wikipage?title=InjectionBegin%20Element">InjectionBegin</a>
</li><li><a href="https://mdxscriptinjection.codeplex.com/wikipage?title=InjectionEnd%20Element">InjectionEnd</a></li></ul>
<h3><a name="Example">Example calculation script</a></h3>
<blockquote>
<ol>
<li>Example simple union using data source view connection string </li><li>Example query Adventure Works DW using data source view connection string </li><li>Example query Adventure Works DW using local connection string </li><li>Example xPath query using local XML source</li></ol>
</blockquote>
<p></p>
<hr>
<h3>1. Example </h3>
<p>Simple union using data source view connection string</p>
<pre><span style="color:green">/*
&lt;MDXInjection&gt;
&lt;InjectionDefinition UniqueId='[UnionExample]'&gt;
  &lt;ProcessStatus&gt;Unprocessed&lt;/ProcessStatus&gt;
  &lt;QueryCommand&gt;
       SELECT 2
       UNION ALL
       SELECT 3
  &lt;/QueryCommand&gt;  
  &lt;ConnectionString&gt;Adventure Works DW&lt;/ConnectionString&gt;
  &lt;LastHandling&gt;2010-06-06T12:59:46.2958023&#43;02:00&lt;/LastHandling&gt;
  &lt;StatusMessage&gt;&lt;/StatusMessage&gt;
&lt;/InjectionDefinition&gt;
&lt;/MDXInjection&gt;
*/

</span><span style="color:blue">CREATE SET </span>[MyUnionExample1]
<span style="color:blue">AS
</span>{    <span style="color:green">/*&lt;InjectionBegin UniqueId='[UnionExample]'/&gt;*/
    /*&lt;InjectionEnd UniqueId='[UnionExample]'/&gt;*/
</span>};</pre>
<p>&nbsp;</p>
<p>Result</p>
<pre><span style="color:blue">CREATE SET </span>[MyUnionExample1]
<span style="color:blue">AS
</span>{    <span style="color:green">/*&lt;InjectionBegin UniqueId='[UnionExample]'/&gt;*/
    </span>2, 3
    <span style="color:green">/*&lt;InjectionEnd UniqueId='[UnionExample]'/&gt;*/
</span>};</pre>
<p>&nbsp;</p>
<hr>
<h3>2. Example </h3>
<p>Connection is taken from Analysis data source view</p>
<pre><span style="color:green">/*
&lt;MDXInjection&gt;
&lt;InjectionDefinition UniqueId='[Geography].[City] by localsource'&gt;
  &lt;ProcessStatus&gt;Unprocessed&lt;/ProcessStatus&gt;
  &lt;ConnectionString&gt;Adventure Works DW&lt;/ConnectionString&gt;
  &lt;QueryCommand&gt;
   SELECT DISTINCT [City]
          FROM [dbo].[DimGeography]
         WHERE [StateProvinceCode] = 'CA'
  &lt;/QueryCommand&gt;  
  &lt;DelimiterString&gt;, &lt;/DelimiterString&gt;
  &lt;RowItemStringFormat&gt;[{0}]&lt;/RowItemStringFormat&gt;
  &lt;LastHandling&gt;2010-06-06T12:59:46.2958023&#43;02:00&lt;/LastHandling&gt;
  &lt;StatusMessage&gt;&lt;/StatusMessage&gt;
&lt;/InjectionDefinition&gt;
&lt;/MDXInjection&gt;
*/

</span><span style="color:blue">CREATE SET </span>[MyGeographyExample2]
<span style="color:blue">AS
</span>{   <span style="color:green">/*&lt;InjectionBegin UniqueId='[Geography].[City] by localsource'/&gt;*/
    /*&lt;InjectionEnd UniqueId='[Geography].[City] by localsource'/&gt;*/
</span>};
</pre>
<p>&nbsp;</p>
<p>Result</p>
<pre><span style="color:blue">CREATE SET </span>[MyGeographyExample2]
<span style="color:blue">AS
</span>{   <span style="color:green">/*&lt;InjectionBegin UniqueId='[Geography].[City] by localsource'/&gt;*/
    </span>[Alhambra], [Alpine], [Auburn], [Baldwin Park], [Barstow], …<br>    <span style="color:green">/*&lt;InjectionEnd UniqueId='[Geography].[City] by localsource'/&gt;  */
</span>};</pre>
<p>&nbsp;</p>
<p></p>
<hr>
<h3>3. Example</h3>
<p>Query Adventure Works DW using local connection string.</p>
<pre><span style="color:green">/*
&lt;MDXInjection&gt;
&lt;InjectionDefinition UniqueId='[Geography].[City]'&gt;
  &lt;ProcessStatus&gt;Unprocessed&lt;/ProcessStatus&gt;
  &lt;ConnectionString&gt;Provider=SQLNCLI10.1;Data Source=localhost;Persist Security Info=False;Integrated Security=SSPI;Initial Catalog=AdventureWorksDW2008&lt;/ConnectionString&gt;
  &lt;QueryCommand&gt;
        SELECT DISTINCT [City]
          FROM [dbo].[DimGeography]
         WHERE [StateProvinceCode] = 'CA'
  &lt;/QueryCommand&gt;  
  &lt;DelimiterString&gt;, &lt;/DelimiterString&gt;
  &lt;RowItemStringFormat&gt;[{0}]&lt;/RowItemStringFormat&gt;
  &lt;LastHandling&gt;2010-06-06T12:59:46.2958023&#43;02:00&lt;/LastHandling&gt;
  &lt;StatusMessage&gt;&lt;/StatusMessage&gt;
&lt;/InjectionDefinition&gt;
&lt;/MDXInjection&gt;
*/

</span><span style="color:blue">CREATE SET </span>[MyGeographyExample3]
<span style="color:blue">AS
</span>{    <span style="color:green">/*&lt;InjectionBegin UniqueId='[Geography].[City]'/&gt;*/
    /*&lt;InjectionEnd UniqueId='[Geography].[City]'/&gt;*/
</span>};
</pre>
<p>&nbsp;</p>
<p>Result</p>
<pre><span style="color:blue">CREATE SET </span>[MyGeographyExample3]
<span style="color:blue">AS
</span>{   <span style="color:green">/*&lt;InjectionBegin UniqueId='[Geography].[City] by localsource'/&gt;*/<br></span><span style="color:green">     </span>[Alhambra], [Alpine], [Auburn], [Baldwin Park], [Barstow], …<br>    <span style="color:green">/*&lt;InjectionEnd UniqueId='[Geography].[City] by localsource'/&gt;  */
</span>};</pre>
<h3>
<hr>
4. Example</h3>
<p>xPath query using local XML source.</p>
<pre><span style="color:green">/*
&lt;MDXInjection&gt;
&lt;InjectionDefinition UniqueId='[Geography].[City] by XML'&gt;
  &lt;ProcessStatus&gt;Unprocessed&lt;/ProcessStatus&gt;
  &lt;ConnectionString&gt;MDXInjection.xml&lt;/ConnectionString&gt;
  &lt;QueryCommand&gt;//dbo.DimGeography/@City&lt;/QueryCommand&gt;  
  &lt;LastHandling&gt;2010-06-06T12:59:46.2958023&#43;02:00&lt;/LastHandling&gt;
  &lt;StatusMessage&gt;&lt;/StatusMessage&gt;
&lt;/InjectionDefinition&gt;
&lt;/MDXInjection&gt;
*/

</span><span style="color:blue">CREATE SET </span>[MyGeographyExample4]
<span style="color:blue">AS
</span>{   <span style="color:green">/*&lt;InjectionBegin UniqueId='[Geography].[City] by XML'/&gt;*/
    /*&lt;InjectionEnd UniqueId='[Geography].[City] by XML'/&gt;*/
</span>};
</pre>
<p>&nbsp;</p>
<p>Source</p>
<pre class="csharpcode"><span class="kwrd">&lt;?</span><span class="html">xml</span> <span class="attr">version</span><span class="kwrd">=&quot;1.0&quot;</span> <span class="attr">encoding</span><span class="kwrd">=&quot;utf-8&quot;</span>?<span class="kwrd">&gt;</span>
<span class="kwrd">&lt;</span><span class="html">root</span><span class="kwrd">&gt;</span>
<span class="kwrd">&lt;</span><span class="html">dbo.DimGeography</span> City=&quot;Alhambra&quot; <span class="kwrd">/&gt;</span>
<span class="kwrd">&lt;</span><span class="html">dbo.DimGeography</span> City=&quot;Alpine&quot; <span class="kwrd">/&gt;</span>
<span class="kwrd">&lt;</span><span class="html">dbo.DimGeography</span> City=&quot;Auburn&quot; <span class="kwrd">/&gt;</span>
<span class="kwrd">&lt;/</span><span class="html">root</span><span class="kwrd">&gt;</span></pre>
<p>&nbsp;</p>
<p>Result</p>
<pre><span style="color:blue">CREATE SET </span>[MyGeographyExample4]
<span style="color:blue">AS
</span>{   <span style="color:green">/*&lt;InjectionBegin UniqueId='[Geography].[City] by localsource'/&gt;*/
    </span>[Alhambra], [Alpine], [Auburn]<br>    <span style="color:green">/*&lt;InjectionEnd UniqueId='[Geography].[City] by localsource'/&gt;  */
</span>};</pre>
</div><div class="ClearBoth">