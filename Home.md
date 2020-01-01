# Welcome to the AutoCite wiki!
## What is AutoCite?

AutoCite is a python application that enables one to automatically create citations for websites in either APA or Chicago formats. With AutoCite, one can focus less on citations and more on actually writing a paper.

For a quick start, just head over to [Autocite.zapto.org](http://autocite.zapto.org) to try it out :)

## Distributions
There are 4 main ways to use AutoCite
1. AutoCite Command Line [AutoCite_CLI.py]
2. AutoCite Graphical User Interface [AutoCite_GUI.pyw / AutoCite_Win_xxxxxx.exe / AutoCite_Linux_xxxxxx]
3. AutoCite Private Server [AutoCite_Web]
4. AutoCite on AWS [[Autocite.zapto.org](http://autocite.zapto.org) / AutoCite_lambda]

## AutoCite Command Line
AutoCite Command Line is a python application with just the bare essentials. 

This is good if you want to use AutoCite as a component of another project or if you just really like command line applications.

### Usage
<pre>USAGE: AutoCite_CLI.py URL FORMAT
Possible Formats:
    Chicago (default)
    apa

Notes:
    Ensure that URL begins with either "http://" or "https://"
</pre>
### Example

<pre>
> python AutoCite_CLI.py https://google.com apa
Citing https://google.com...
Citation format set as apa
Google (n.d). Retrieved from https://google.com
</pre>
### Dependencies
1. Python 3.7+
2. Beautiful Soup 4 (Python Module)
3. Python Date Utility (Python Module)

#### Installation (Use pip instead of pip3 for windows)
<pre>
pip3 install bs4 python-dateutil
</pre>

## AutoCite Graphical User Interface
AutoCite_GUI is the fastest and most direct way to create citations as the code is run directly on your own machine (unlike AutoCite on AWS). Simply download the executable for your operating system and run it! 

Use this if you want quick citations and dislike having to keep visit the online page.

Install the same dependencies as for AutoCite Command Line to run the python version of the GUI. 

## AutoCite Private Server
AutoCite Private Server is a flask webserver that serves a webpage where one can use AutoCite from. This is useful in the context of creating a home/company/school wide solution for citation needs.

Use this if you are a system admin or something

### Dependencies
1. Python 3.7+
2. Beautiful Soup 4 (Python Module)
3. Python Date Utility (Python Module)
4. Flash (Python Module)
5. Gunicorn3 (Linux Package)

#### Installation (for Debian based Linux distributions)
<pre>
pip3 install bs4 python-dateutil flask
sudo apt-get install gunicorn3
</pre>

#### Quick Start 
<pre>
git clone https://github.com/BrandonTang89/AutoCite.git
cd AutoCite_Web
chmod +x run_deployment_server.sh
./run_deployment_server.sh
</pre>

## AutoCite on AWS

AutoCite on AWS is the primary way that most people will have access to AutoCite. Static site hosting on AWS Simple Storage Service (S3) and AWS CloudFront caching is used to serve the webpage. AWS lambda is use for the main citation work. AWS RDS is used as a cache for the citations to reduce latency and reduce AWS lambda requests.
