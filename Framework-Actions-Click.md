<h1> package com.cgi.code.testng; </h1>

<h2>Click<actionParams></h2>

<b>Type Parameters:</b>

<p> ActionParams - The object that captures usable data for the method. </p>

<h3> Description </h3>

<p> The purpose of left click is to allow the framework to click on elements on a web page. It is able to do so by first having the navigate method called, and then reading the data request from the ActionParams method. With that data it then finds the element on a web page and proceeds to click it. If the element is not found, an error is raised and placed in its current report.  </p>