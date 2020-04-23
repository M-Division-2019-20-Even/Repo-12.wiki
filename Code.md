<pre>
<font color="#00979c">int</font> <font color="#000000">s1</font><font color="#434f54">=</font><font color="#000000">22</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">s2</font><font color="#434f54">=</font><font color="#000000">23</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">n1</font><font color="#434f54">=</font><font color="#000000">24</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">n2</font><font color="#434f54">=</font><font color="#000000">25</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">n3</font><font color="#434f54">=</font><font color="#000000">26</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">n4</font><font color="#434f54">=</font><font color="#000000">27</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">led_1</font><font color="#434f54">=</font><font color="#000000">28</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">led_2</font><font color="#434f54">=</font><font color="#000000">29</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">led_3</font><font color="#434f54">=</font><font color="#000000">30</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">led_4</font><font color="#434f54">=</font><font color="#000000">31</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">led_5</font><font color="#434f54">=</font><font color="#000000">32</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">pirPin1</font> <font color="#434f54">=</font> <font color="#000000">2</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">pirPin2</font> <font color="#434f54">=</font> <font color="#000000">3</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">pirPin3</font> <font color="#434f54">=</font> <font color="#000000">4</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">counter1</font> <font color="#434f54">=</font> <font color="#000000">0</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">counter2</font> <font color="#434f54">=</font> <font color="#000000">0</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">counter3</font> <font color="#434f54">=</font> <font color="#000000">0</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">laststate1</font> <font color="#434f54">=</font> <font color="#00979c">HIGH</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">laststate2</font> <font color="#434f54">=</font> <font color="#00979c">HIGH</font><font color="#000000">;</font>
<font color="#00979c">int</font> <font color="#000000">laststate3</font> <font color="#434f54">=</font> <font color="#00979c">HIGH</font><font color="#000000">;</font>
<font color="#434f54">&#47;&#47;Global variable declaration&#47;&#47;</font>


<font color="#5e6d03">#include</font> <font color="#434f54">&lt;</font><b><font color="#d35400">LiquidCrystal</font></b><font color="#434f54">.</font><font color="#000000">h</font><font color="#434f54">&gt;</font>

<font color="#434f54">&#47;&#47; Defining LCD and Pins for interfacing.</font>

<b><font color="#d35400">LiquidCrystal</font></b> <font color="#000000">lcd1</font><font color="#000000">(</font><font color="#000000">6</font><font color="#434f54">,</font> <font color="#000000">5</font><font color="#434f54">,</font> <font color="#000000">9</font><font color="#434f54">,</font><font color="#000000">33</font><font color="#434f54">,</font><font color="#000000">34</font><font color="#434f54">,</font><font color="#000000">35</font><font color="#000000">)</font><font color="#000000">;</font> <font color="#434f54">&#47;&#47;Display 1&#47;&#47;</font>
<b><font color="#d35400">LiquidCrystal</font></b> <font color="#000000">lcd2</font><font color="#000000">(</font><font color="#000000">11</font><font color="#434f54">,</font> <font color="#000000">13</font><font color="#434f54">,</font> <font color="#000000">15</font><font color="#434f54">,</font><font color="#000000">36</font><font color="#434f54">,</font><font color="#000000">37</font><font color="#434f54">,</font><font color="#000000">38</font><font color="#000000">)</font><font color="#000000">;</font> <font color="#434f54">&#47;&#47;Display 2&#47;&#47;</font>
<b><font color="#d35400">LiquidCrystal</font></b> <font color="#000000">lcd3</font><font color="#000000">(</font><font color="#000000">17</font><font color="#434f54">,</font> <font color="#000000">19</font><font color="#434f54">,</font> <font color="#000000">21</font><font color="#434f54">,</font><font color="#000000">39</font><font color="#434f54">,</font><font color="#000000">40</font><font color="#434f54">,</font><font color="#000000">41</font><font color="#000000">)</font><font color="#000000">;</font> <font color="#434f54">&#47;&#47;Display 3&#47;&#47;</font>



<font color="#00979c">void</font> <font color="#5e6d03">setup</font><font color="#000000">(</font><font color="#000000">)</font> <font color="#000000">{</font>
 &nbsp;&nbsp;
 &nbsp;<font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">s1</font><font color="#434f54">,</font><font color="#00979c">INPUT</font><font color="#000000">)</font><font color="#000000">;</font><font color="#434f54">&#47;&#47;Subsystem 1 IR sensor&#47;&#47;</font>
 &nbsp;<font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">s2</font><font color="#434f54">,</font><font color="#00979c">INPUT</font><font color="#000000">)</font><font color="#000000">;</font><font color="#434f54">&#47;&#47;Subsystem 2 IR sensor&#47;&#47;</font>
 &nbsp;<font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">pirPin1</font><font color="#434f54">,</font> <font color="#00979c">INPUT</font><font color="#000000">)</font><font color="#000000">;</font><font color="#434f54">&#47;&#47;Counting sensor 1&#47;&#47;</font>
<font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">pirPin2</font><font color="#434f54">,</font> <font color="#00979c">INPUT</font><font color="#000000">)</font><font color="#000000">;</font><font color="#434f54">&#47;&#47;Counting sensor 2&#47;&#47;</font>
<font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">pirPin3</font><font color="#434f54">,</font> <font color="#00979c">INPUT</font><font color="#000000">)</font><font color="#000000">;</font><font color="#434f54">&#47;&#47;Counting sensor 3&#47;&#47;</font>
 &nbsp;<font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">n1</font><font color="#434f54">,</font><font color="#00979c">OUTPUT</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">n2</font><font color="#434f54">,</font><font color="#00979c">OUTPUT</font><font color="#000000">)</font><font color="#000000">;</font><font color="#434f54">&#47;&#47;DC motor subsystem 1&#47;&#47;</font>
 &nbsp;&nbsp;<font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">n3</font><font color="#434f54">,</font><font color="#00979c">OUTPUT</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">n4</font><font color="#434f54">,</font><font color="#00979c">OUTPUT</font><font color="#000000">)</font><font color="#000000">;</font><font color="#434f54">&#47;&#47;DC motor subsystem 2&#47;&#47;</font>
 &nbsp;&nbsp;<font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">led_1</font><font color="#434f54">,</font><font color="#00979c">OUTPUT</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">led_2</font><font color="#434f54">,</font><font color="#00979c">OUTPUT</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">led_3</font><font color="#434f54">,</font><font color="#00979c">OUTPUT</font><font color="#000000">)</font><font color="#000000">;</font><font color="#434f54">&#47;&#47;LED&#47;&#47;</font>
 &nbsp;<font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">led_4</font><font color="#434f54">,</font><font color="#00979c">OUTPUT</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#d35400">pinMode</font><font color="#000000">(</font><font color="#000000">led_5</font><font color="#434f54">,</font><font color="#00979c">OUTPUT</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#000000">lcd1</font><font color="#434f54">.</font><font color="#d35400">begin</font><font color="#000000">(</font><font color="#000000">16</font><font color="#434f54">,</font><font color="#000000">2</font><font color="#000000">)</font><font color="#000000">;</font> &nbsp;
<font color="#000000">lcd1</font><font color="#434f54">.</font><font color="#d35400">home</font> <font color="#000000">(</font><font color="#000000">)</font><font color="#000000">;</font> &nbsp;
<font color="#000000">lcd2</font><font color="#434f54">.</font><font color="#d35400">begin</font><font color="#000000">(</font><font color="#000000">16</font><font color="#434f54">,</font><font color="#000000">2</font><font color="#000000">)</font><font color="#000000">;</font> &nbsp;
<font color="#000000">lcd2</font><font color="#434f54">.</font><font color="#d35400">home</font> <font color="#000000">(</font><font color="#000000">)</font><font color="#000000">;</font>
<font color="#000000">lcd3</font><font color="#434f54">.</font><font color="#d35400">begin</font><font color="#000000">(</font><font color="#000000">16</font><font color="#434f54">,</font><font color="#000000">2</font><font color="#000000">)</font><font color="#000000">;</font> &nbsp;
<font color="#000000">lcd3</font><font color="#434f54">.</font><font color="#d35400">home</font> <font color="#000000">(</font><font color="#000000">)</font><font color="#000000">;</font> &nbsp;
 
 
<font color="#000000">}</font>


<font color="#00979c">void</font> <font color="#5e6d03">loop</font><font color="#000000">(</font><font color="#000000">)</font> <font color="#000000">{</font>
 &nbsp;&nbsp;
 <font color="#00979c">int</font> <font color="#000000">sensor_1</font><font color="#434f54">=</font><font color="#d35400">digitalRead</font><font color="#000000">(</font><font color="#000000">s1</font><font color="#000000">)</font><font color="#000000">;</font>
 <font color="#00979c">int</font> <font color="#000000">sensor_2</font><font color="#434f54">=</font><font color="#d35400">digitalRead</font><font color="#000000">(</font><font color="#000000">s2</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;
 <font color="#00979c">int</font> <font color="#000000">state1</font> <font color="#434f54">=</font> <font color="#d35400">digitalRead</font><font color="#000000">(</font><font color="#000000">pirPin1</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#00979c">int</font> <font color="#000000">state2</font> <font color="#434f54">=</font> <font color="#d35400">digitalRead</font><font color="#000000">(</font><font color="#000000">pirPin2</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#00979c">int</font> <font color="#000000">state3</font> <font color="#434f54">=</font> <font color="#d35400">digitalRead</font><font color="#000000">(</font><font color="#000000">pirPin3</font><font color="#000000">)</font><font color="#000000">;</font>
<font color="#5e6d03">if</font><font color="#000000">(</font><font color="#000000">sensor_1</font><font color="#434f54">==</font><font color="#00979c">LOW</font><font color="#000000">)</font>
<font color="#000000">{</font>
 &nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">led_1</font><font color="#434f54">,</font><font color="#00979c">HIGH</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">n1</font><font color="#434f54">,</font><font color="#00979c">HIGH</font><font color="#000000">)</font><font color="#000000">;</font><font color="#434f54">&#47;&#47;GLow LED and start motor of substem 1&#47;&#47;</font>
 &nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">n2</font><font color="#434f54">,</font><font color="#00979c">LOW</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;&nbsp;
 &nbsp;&nbsp;
 &nbsp;&nbsp;
 &nbsp;&nbsp;
<font color="#000000">}</font>
<font color="#5e6d03">else</font> <font color="#5e6d03">if</font><font color="#000000">(</font><font color="#000000">sensor_1</font><font color="#434f54">==</font><font color="#00979c">HIGH</font><font color="#000000">)</font>
 &nbsp;<font color="#000000">{</font>
 &nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">n1</font><font color="#434f54">,</font><font color="#00979c">LOW</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">n2</font><font color="#434f54">,</font><font color="#00979c">LOW</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;&nbsp;
 &nbsp;<font color="#000000">}</font>
<font color="#5e6d03">else</font> <font color="#5e6d03">if</font><font color="#000000">(</font><font color="#000000">sensor_2</font><font color="#434f54">==</font><font color="#00979c">LOW</font><font color="#000000">)</font>
<font color="#000000">{</font>
 &nbsp;&nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">led_2</font><font color="#434f54">,</font><font color="#00979c">HIGH</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">n3</font><font color="#434f54">,</font><font color="#00979c">HIGH</font><font color="#000000">)</font><font color="#000000">;</font><font color="#434f54">&#47;&#47;GLow LED and start motor of substem 2&#47;&#47;</font>
 &nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">n4</font><font color="#434f54">,</font><font color="#00979c">LOW</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;
<font color="#000000">}</font> 
 <font color="#5e6d03">else</font> &nbsp;<font color="#5e6d03">if</font><font color="#000000">(</font><font color="#000000">sensor_2</font><font color="#434f54">==</font><font color="#00979c">HIGH</font><font color="#000000">)</font>
 &nbsp;<font color="#000000">{</font>
 &nbsp;
 &nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">n3</font><font color="#434f54">,</font><font color="#00979c">LOW</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">n4</font><font color="#434f54">,</font><font color="#00979c">LOW</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;<font color="#000000">}</font>
<font color="#5e6d03">else</font> <font color="#5e6d03">if</font><font color="#000000">(</font><font color="#000000">laststate1</font> <font color="#434f54">==</font> <font color="#00979c">LOW</font> <font color="#434f54">&amp;&amp;</font> <font color="#000000">state1</font> <font color="#434f54">==</font> <font color="#00979c">HIGH</font><font color="#000000">)</font> <font color="#434f54">&#47;&#47; only count on a LOW-&gt; HIGH transition</font>
 &nbsp;<font color="#000000">{</font>
 &nbsp;&nbsp;&nbsp;&nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">led_3</font><font color="#434f54">,</font><font color="#00979c">HIGH</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">counter1</font><font color="#434f54">++</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">lcd1</font><font color="#434f54">.</font><font color="#d35400">print</font><font color="#000000">(</font><font color="#000000">counter1</font><font color="#000000">)</font><font color="#000000">;</font> 
 &nbsp;<font color="#000000">}</font>
 &nbsp;<font color="#5e6d03">else</font> <font color="#5e6d03">if</font> <font color="#000000">(</font><font color="#000000">laststate2</font> <font color="#434f54">==</font> <font color="#00979c">LOW</font> <font color="#434f54">&amp;&amp;</font> <font color="#000000">state2</font> <font color="#434f54">==</font> <font color="#00979c">HIGH</font><font color="#000000">)</font> <font color="#434f54">&#47;&#47; only count on a LOW-&gt; HIGH transition</font>
 &nbsp;<font color="#000000">{</font>
 &nbsp;&nbsp;&nbsp;&nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">led_4</font><font color="#434f54">,</font><font color="#00979c">HIGH</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">counter2</font><font color="#434f54">++</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">lcd2</font><font color="#434f54">.</font><font color="#d35400">print</font><font color="#000000">(</font><font color="#000000">counter2</font><font color="#000000">)</font><font color="#000000">;</font> 
 &nbsp;<font color="#000000">}</font>
 &nbsp;<font color="#5e6d03">else</font> <font color="#5e6d03">if</font> <font color="#000000">(</font><font color="#000000">laststate3</font> <font color="#434f54">==</font> <font color="#00979c">LOW</font> <font color="#434f54">&amp;&amp;</font> <font color="#000000">state3</font> <font color="#434f54">==</font> <font color="#00979c">HIGH</font><font color="#000000">)</font> <font color="#434f54">&#47;&#47; only count on a LOW-&gt; HIGH transition</font>
 &nbsp;<font color="#000000">{</font>
 &nbsp;&nbsp;&nbsp;&nbsp;<font color="#d35400">digitalWrite</font><font color="#000000">(</font><font color="#000000">led_5</font><font color="#434f54">,</font><font color="#00979c">HIGH</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">counter3</font><font color="#434f54">++</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">lcd3</font><font color="#434f54">.</font><font color="#d35400">print</font><font color="#000000">(</font><font color="#000000">counter3</font><font color="#000000">)</font><font color="#000000">;</font> 
 &nbsp;<font color="#000000">}</font>
 &nbsp;<font color="#000000">laststate1</font> <font color="#434f54">=</font> <font color="#000000">state1</font><font color="#000000">;</font> &nbsp;<font color="#434f54">&#47;&#47; remember last state</font>
 &nbsp;<font color="#000000">laststate2</font> <font color="#434f54">=</font> <font color="#000000">state2</font><font color="#000000">;</font>
 &nbsp;<font color="#000000">laststate3</font> <font color="#434f54">=</font> <font color="#000000">state3</font><font color="#000000">;</font>
 &nbsp;&nbsp;
 &nbsp;&nbsp;


 &nbsp;&nbsp;
 &nbsp;
 &nbsp;
 &nbsp;
<font color="#000000">}</font>

</pre>