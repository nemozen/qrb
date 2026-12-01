---
title: QRB Labs software
---

### MDB

MDB is QRB Labs' minimalist open source mining monitoring and management software, built on top of the ELK stack.

<img style="max-width: 560px; width: 100%;" alt="QRB Labs MDB architecture" src="images/mdb.svg" class="svg-with-background"/>

#### Features

<div style="padding: 16px">
<ul>
	<li>ultra-lightweight machine database in Google sheets</li>
	<li>miner_status tool to monitor miners via API (MicroBT, Bitmain, and Auradine supported)</li>
	<li>dashboard and search engine for history and real-time analysis</li>
	<li>rack visualization integrated with real-time status monitoring</li>
	<li>environment monitoring via temperature and humidity sensors</li>
	<li>automated feedback control of water circulation in water curtains</li>
	<li>network video recording and analysis for security cameras</li>
</ul>
</div>

<iframe width="560" height="315" src="https://www.youtube.com/embed/utsy4qK2g2Y?si=kkvfWQMg_0cUU4K-" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

<div class="gallery-no-lightbox">

  <div class="gallery-item">
	<p><strong>Rack Visualization:</strong> See the real-time status and health of your mining racks at a glance.</p>
	<img src="images/mdbrackview.png" alt="MDB Rack View Screenshot">
  </div>
  <div class="gallery-item">
	<p><strong>Video Search & Analysis:</strong> Quickly find and review footage from your security cameras.</p>
	<img src="images/mdbvideosearch.png" alt="MDB Video Search Interface Screenshot">
  </div>
  <div class="gallery-item">
	<p><strong>ELK Stack Dashboard:</strong> Monitor your mining operations with comprehensive real-time data visualization.</p>
	<img src="images/monelk.png" alt="MDB ELK Stack Dashboard Screenshot">
  </div>

</div>

[Github repository](https://github.com/QRB-Labs/qrb)
