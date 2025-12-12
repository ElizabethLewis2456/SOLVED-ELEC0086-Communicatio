Download Link: https://assignmentchef.com/product/SOLVED-ELEC0086-Communicatio

<p></p>
<p>
	<span><strong>ELEC0086 CSM Lab Scripts by Kai-Kit Wong (version 2025-2026)</strong></span> 
</p>
<p>
	<b><span>MSc</span></b><b><span> </span></b><b><span>Module: Communications Systems</span></b><b><span> </span></b><b><span>Modell</span></b><b><span>ing</span></b> 
</p>
<p>
	<b><span>Lab Session</span></b><b><span> </span></b><b><span>1 – Simulating OFDM Communications Systems</span></b><b><span> </span></b><b><span>in</span></b><b><span> </span></b><b><span>Frequency Selective</span></b><b><span> </span></b><b><span>Fading</span></b><b><span> </span></b><b><span>Channels</span></b> 
</p>
<p>
	<b><i>This lab sheet has to b</i></b><b><i>e read in conjunction</i></b><b><i> </i></b><b><i>with the lecture</i></b><b><i> </i></b><b><i>notes</i></b><b><i> </i></b><b><i>on</i></b><b><i> </i></b><b><i>OFDM!</i></b>
</p>
<p>
	<u>1.1 Simulation of</u><u> </u><u>L-Ray</u><u> </u><u>E</u><u>qual-Power</u><u> </u><u>Rayleigh</u><u> </u><u>Fading Channels</u> 
</p>
<p>
	 
</p>
<p>
	1.1.1 Generate a&nbsp;Poisson&nbsp;random&nbsp;variable&nbsp;L to decide the&nbsp;number&nbsp;of&nbsp;rays&nbsp;of the&nbsp;channel.
</p>
<p>
	1.1.2 Generate&nbsp;L complex fading coefficients, each&nbsp;has&nbsp;a&nbsp;Rayleigh&nbsp;distributed&nbsp;amplitude&nbsp;and&nbsp;a&nbsp;uniformly&nbsp;distributed&nbsp;phase&nbsp;(α1,&nbsp;α2,&nbsp;α3,&nbsp;… &nbsp;αL)
</p>
<p>
	1.1.3&nbsp;Using&nbsp;uniform&nbsp;random variables from 0 to&nbsp;2 to&nbsp;model the&nbsp;time&nbsp;delays&nbsp;for&nbsp;the&nbsp;rays.&nbsp;Generate&nbsp;L&nbsp;delays&nbsp;(τ1,&nbsp;τ2,&nbsp;τ3, <span>…</span> τL)
</p>
<p>
	1.1.4&nbsp;Plot the channel&nbsp;impulse&nbsp;response&nbsp;(hint:&nbsp;use “stem”&nbsp;instead of&nbsp;“plot”).&nbsp;Make sure the <b><i>average</i></b><b><i> </i></b>power&nbsp;of&nbsp;the channel&nbsp;is the same&nbsp;(e.g.,&nbsp;unity)&nbsp;regardless of the&nbsp;number of&nbsp;rays&nbsp;in&nbsp;the&nbsp;channel.&nbsp;This&nbsp;means&nbsp;that&nbsp;we&nbsp;want
</p>
<p>
	E[|α1&nbsp;|&nbsp;2]+&nbsp;E[|α2&nbsp;|&nbsp;2]+ ··· +&nbsp;E[|αL&nbsp;|&nbsp;2] = 1
</p>
<p>
	If the average&nbsp;power of each&nbsp;ray&nbsp;is assumed to&nbsp;be&nbsp;the&nbsp;same,&nbsp;then&nbsp;you&nbsp;can&nbsp;set&nbsp;E[|αi&nbsp;|2]=1/L&nbsp;to&nbsp;achieve&nbsp;this.
</p>
<p>
	1.1.5&nbsp;Repeat the above to generate a&nbsp;number of&nbsp;independent&nbsp;realisations&nbsp;of the&nbsp;channel&nbsp;impulse&nbsp;response.
</p>
<p>
	<u>1.2 Simulation of</u><u> </u><u>QPS</u><u>K</u><u> </u><u>symbols</u> 
</p>
<p>
	1.2.1 Generate a sequence of&nbsp;N&nbsp;independent&nbsp;QPSK&nbsp;symbols&nbsp;(<i>s</i>)
</p>
<p>
	<u>1.3 Simulation of the</u><u> </u><u>Input-Output</u><u> </u><u>R</u><u>elationship</u> 
</p>
<p>
	1.3.1 Assuming f&nbsp;is a&nbsp;rectangular function, obtain <i>g</i>m,n
</p>
<p>
	 
</p>
<p>
	1.3.2 Generate a sequence of&nbsp;N&nbsp;independent&nbsp;noise&nbsp;samples&nbsp;(mean&nbsp;0, variance&nbsp;σ2)&nbsp;(<i>n</i>)
</p>
<p>
	1.3.3 Generate the sequence&nbsp;of <i>y</i>m
</p>
<p>
	1.3.4 Write a&nbsp;MATLAB code that obtains the&nbsp;symbol&nbsp;error&nbsp;rate&nbsp;(SER)&nbsp;for&nbsp;the&nbsp;system.&nbsp;Note&nbsp;that&nbsp;in&nbsp;order&nbsp;to <span>perform. detection, one&nbsp;must first&nbsp;remove the&nbsp;perturbation of the&nbsp;channel&nbsp;carrying the&nbsp;message. Therefore,&nbsp;we should&nbsp;perform. detection&nbsp;based on the following&nbsp;signal</span> 
</p>
<p>
	<span><br>
</span> 
</p>
<p>
	Also,&nbsp;it&nbsp;is&nbsp;important to&nbsp;note that SER&nbsp;results should&nbsp;be averaged over&nbsp;the&nbsp;randomness&nbsp;of&nbsp;the&nbsp;channel <i>h</i> 
</p>
<p>
	1.3.5&nbsp;Plot the SER&nbsp;results against&nbsp;10log10(1/σ2). You can try to&nbsp;change&nbsp;some&nbsp;parameters&nbsp;to&nbsp;see&nbsp;how&nbsp;the&nbsp;results&nbsp;are affected, e.g., the&nbsp;number of&nbsp;rays, the&nbsp;delay&nbsp;spread, the&nbsp;pulse&nbsp;shape,&nbsp;etc.
</p>
<p>
	<u>1.4 Simulation of the</u><u> </u><u>OFDM</u><u> </u><u>System</u> 
</p>
<p>
	1.4.1 Obtain the circulant&nbsp;channel&nbsp;matrix
</p>
<p>
	 
</p>
<p>
	1.4.2 Generate the&nbsp;IFFT&nbsp;of <i>s</i> 
</p>
<p>
	1.4.3 Obtain the sequence of <i>y</i><i> </i>(<i>y</i><i> </i>= <i>G</i>*IFFT(<i>s</i>)&nbsp;+ <i>n</i>)
</p>
<p>
	1.4.4 Obtain the&nbsp;FFT&nbsp;of <i>y</i> 
</p>
<p>
	1.4.5 Write a&nbsp;MATLAB code that obtains the&nbsp;SER&nbsp;for&nbsp;the&nbsp;system&nbsp;assuming&nbsp;the&nbsp;channels&nbsp;are&nbsp;known
</p>
<p>
	1.4.6&nbsp;Plot the SER&nbsp;results against&nbsp;10log10(1/<span>σ</span>2)
</p>
<p>
	<b><u>Bonus Tasks </u></b><u>Channel</u><u> </u><u>Estimation and</u><u> </u><u>Error Correction Coding</u> 
</p>
<p align="justify">
	B1&nbsp;Repeat the simulations of&nbsp;1.4&nbsp;but assuming that the&nbsp;channels&nbsp;need&nbsp;to&nbsp;be&nbsp;estimated.&nbsp;Hint:&nbsp;channels&nbsp;h&nbsp;can&nbsp;be estimated&nbsp;by first sending&nbsp;known symbols&nbsp;(called&nbsp;pilots) and&nbsp;then&nbsp;the&nbsp;estimated&nbsp;channels&nbsp;can&nbsp;be&nbsp;used&nbsp;for&nbsp;the detection of&nbsp;unknown&nbsp;symbols.
</p>
<p>
	B2&nbsp;Repeat the simulations of&nbsp;1.4 with&nbsp;1.5.1 and&nbsp;add&nbsp;repetition&nbsp;coding&nbsp;with&nbsp;rate&nbsp;1/3.&nbsp;Note that&nbsp;your&nbsp;SER <span>results show steeper decline&nbsp;if coding&nbsp;is&nbsp;used. Also,&nbsp;use the&nbsp;simulation&nbsp;results&nbsp;to&nbsp;estimate&nbsp;the&nbsp;diversity&nbsp;order&nbsp;of the system.</span> 
</p>
<p>
	B3&nbsp;In OFDM systems, the SER will&nbsp;be&nbsp;dominated&nbsp;by the&nbsp;worst&nbsp;subcarriers. To&nbsp;improve&nbsp;the&nbsp;SER&nbsp;of the&nbsp;system,&nbsp;it&nbsp;is&nbsp;possible to disable the worst subcarriers&nbsp;but transmit&nbsp;at&nbsp;higher&nbsp;rates for those&nbsp;good&nbsp;subcarriers.&nbsp;Design&nbsp;a system to take advantage of this observation&nbsp;and&nbsp;study&nbsp;its&nbsp;performance&nbsp;using&nbsp;simulations.
</p>
<p>
	<b><u>Lab</u></b><b><u> </u></b><b><u>report Submission</u></b> 
</p>
<p>
	1. A&nbsp;lab&nbsp;report&nbsp;needs to&nbsp;be submitted online on&nbsp;Moodle&nbsp;on&nbsp;or&nbsp;before <b>4PM</b><b> </b><b>20</b><b>th</b><b> </b><b>JAN</b><b> </b><b>2026</b><b> </b><b>(TUESDAY)</b> 
</p>
<p>
	2. The&nbsp;lab&nbsp;report will&nbsp;be&nbsp;marked and the&nbsp;marks will contribute&nbsp;50%&nbsp;of your&nbsp;overall&nbsp;marks&nbsp;for&nbsp;CSM
</p>
<p>
	3.&nbsp;In the&nbsp;lab&nbsp;report, you will&nbsp;need to&nbsp;include the following&nbsp;(but&nbsp;not&nbsp;limited to):
</p>
<p>
	• &nbsp;&nbsp;An&nbsp;introduction section that describes the&nbsp;lab&nbsp;(<b>only</b><b> </b><b>LAB SESSION</b><b> </b><b>1</b>)
</p>
<p>
	• &nbsp;&nbsp;A discussion section that discusses the&nbsp;assumptions&nbsp;of the&nbsp;simulations&nbsp;specific to&nbsp;the&nbsp;lab,&nbsp;and&nbsp;the&nbsp;results obtained from the simulations
</p>
<p>
	• &nbsp;&nbsp;Some extra simulations that are&nbsp;related&nbsp;but&nbsp;not&nbsp;done&nbsp;in&nbsp;the&nbsp;lab
</p>
<p>
	• &nbsp;&nbsp;A conclusion&nbsp;section
</p>
<p>
	• &nbsp;&nbsp;Include your&nbsp;MATLAB&nbsp;code&nbsp;as&nbsp;appendices
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com