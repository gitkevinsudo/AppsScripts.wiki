<h2 data-start="104" data-end="149">📦 Release Notes — Bible QOTD Bot v1.0.2</h2>
<p data-start="150" data-end="210"><strong data-start="150" data-end="167">Release Date:</strong> October 5, 2025<br data-start="183" data-end="186">
<strong data-start="186" data-end="197">Author:</strong> gitkevinsudo</p>
<h3 data-start="212" data-end="231">🆕 New Features</h3>
<ul data-start="232" data-end="714">
<li data-start="232" data-end="481">
<p data-start="234" data-end="317"><strong data-start="234" data-end="257">Custom Bot Identity</strong><br data-start="257" data-end="260">
Added full Discord identity support for the QOTD bot!</p>
<ul data-start="320" data-end="481">
<li data-start="320" data-end="406">
<p data-start="322" data-end="406">Posts now display with a custom <strong data-start="354" data-end="366">username</strong> (<code data-start="368" data-end="387">📖 Bible QOTD Bot</code>) and <strong data-start="393" data-end="403">avatar</strong>.</p>
</li>
<li data-start="409" data-end="481">
<p data-start="411" data-end="481">Makes daily posts more recognizable and branded in Discord channels.</p>
</li>
</ul>
</li>
<li data-start="483" data-end="714">
<p data-start="485" data-end="514"><strong data-start="485" data-end="512">Separate Admin Identity</strong></p>
<ul data-start="517" data-end="714">
<li data-start="517" data-end="620">
<p data-start="519" data-end="620">Admin alert messages now use a distinct <strong data-start="559" data-end="577">alert username</strong> (<code data-start="579" data-end="596">🛎️ QOTD Alerts</code>) and optional avatar.</p>
</li>
<li data-start="623" data-end="714">
<p data-start="625" data-end="714">Helps clearly distinguish between community posts and maintenance/system notifications.</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="716" data-end="735">⚙️ Improvements</h3>
<ul data-start="736" data-end="1278">
<li data-start="736" data-end="978">
<p data-start="738" data-end="779"><strong data-start="738" data-end="777">Refactored Webhook Payload Handling</strong></p>
<ul data-start="782" data-end="978">
<li data-start="782" data-end="900">
<p data-start="784" data-end="900">Introduced a reusable <code data-start="806" data-end="822">withIdentity()</code> helper to attach usernames and avatars consistently to any webhook message.</p>
</li>
<li data-start="903" data-end="978">
<p data-start="905" data-end="978">Both the primary and secondary webhooks now support identity injection.</p>
</li>
</ul>
</li>
<li data-start="980" data-end="1123">
<p data-start="982" data-end="1004"><strong data-start="982" data-end="1002">Version Tracking</strong></p>
<ul data-start="1007" data-end="1123">
<li data-start="1007" data-end="1123">
<p data-start="1009" data-end="1123">Updated embedded footer to show current version (<code data-start="1058" data-end="1066">v1.0.2</code>) for easier troubleshooting and deployment visibility.</p>
</li>
</ul>
</li>
<li data-start="1125" data-end="1278">
<p data-start="1127" data-end="1149"><strong data-start="1127" data-end="1147">Code Consistency</strong></p>
<ul data-start="1152" data-end="1278">
<li data-start="1152" data-end="1278">
<p data-start="1154" data-end="1278">Synchronized payload structure with the existing raffle bot to maintain uniform style and readability across both scripts.</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="1280" data-end="1304">🧩 Technical Summary</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Component | Description
-- | --
Main Post | Embed message to channel webhook with custom username + avatar
Admin Alerts | Separate webhook with optional custom name/avatar
Versioning | Updated footer + version control
Helper Function | Added withIdentity() for modular identity logic

</div></div>
<h3 data-start="1649" data-end="1673">🐛 Fixes / Stability</h3>
<ul data-start="1674" data-end="1818">
<li data-start="1674" data-end="1732">
<p data-start="1676" data-end="1732">Improved webhook retry resilience from earlier builds.</p>
</li>
<li data-start="1733" data-end="1818">
<p data-start="1735" data-end="1818">Prevents duplicate “already posted today” executions with lock and date tracking.</p></li></ul>