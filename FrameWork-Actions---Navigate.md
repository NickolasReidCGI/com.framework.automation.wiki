<h1>package com.cgi.code.testng;</h1>

<h2>NavigateURL<actionParams></h2>

<b>Type Parameters:</b>

<p> ActionParams - The object that captures usable data for the method. </p>

<h3> Description </h3>

<p> The purpose of this method is to help the framework navigate to a page predefined by a user in a browser. It does so by first taking an ActionParams object as a parameter and then uses this object to pull data from the data source which should have a valid URL. Once the URL is pulled in, the framework calls upon its web driver to call the get method which them returns the web page. </p>

<h3> Example </h3>

<p> Assuming a user wants the framework to navigate to https://www.google.com, they would enter the action keyword navigate as a keyword, and also attaches the URL. With both selected, the application would then read into the data, and utilize its web driver to pull the page. With the page pulled the application can now analyze a page for additional tasks.</p>

