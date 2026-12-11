# Getting Started with `ietfdata` library
Author(s): Ryo Yanagida (ryo@htonl.net)

[`ietfdata`](https://github.com/glasgow-ipl/ietfdata) python library simplifies the interactions with the datatracker and 
the mail archive. This also has a way to keep a snapshot in `sqlite` format, 
reducing load on the respective servers.

## Using `ietfdata` library interactively against a live datatracker
This is the simplest way of using `ietfdata` library, but only suitable for a
small set of data.

1. install `ietfdata` library by running 
	`pip install ietfdata`
2. open python interactive shell 
3. import the library:
	`from ietfdata.datatracker import *`
4. instantiate `DataTracker` object against the live datatracker instance
	`dt = DataTracker(DTBackendLive())`
5. query against `dt` 

## Using `ietfdata` library in a python project with local snapshot
This is better suited for anything more than a few manual queries

1. install `ietfdata` library via python virtual environment mechanism
	- stating `ietfdata` in `pipfile` with pipenv (either using pipenv directly or via uv) 
	- stating `ietfdata` in `requirements.txt` with python virtual env 
2. activate virtual environment
3. create a new python script with below:
	```python
		from ietfdata.datatracker import *
		dt = DataTracker(DTBackendArchive("archive/ietf-dt.sqlite"))
	```
4. run the script! (and probably debug...) 

This will create `ietf-dt.sqlite` file containing items queried and anything 
not in the file will be queried to the live datatracker.

### Getting a snapshot of Datatracker using `ietfdata` library
Perhaps you may want to pre-fetch the current state of datatracker at the start.
This can be achieved with the below: 
```bash
  python3 -m ietfdata.tools.download_dt archive/ietf-dt.sqlite
```
This has to be run in the virtual environment. Either by first activating it or 
by running it with `pipenv run` prefixed.

## Interacting with IETF Datatracker data using `ietfdata` library
Once the DataTracker object is instantiated (in this case as `dt`), various 
information can be fetched through this.

### Person
Information about a person can be fetched via email:
```python
p = dt.person_from_email("ryo@htonl.net")
```
If the datatracker API URI is already known: 
```python
p = dt.person("/api/v1/person/person/125662/")
```

Alternatively, `people()` could be used to fetch person entities matching the 
parameter:
```python
ps = dt.people(name="Ryo Yanagida")
for p in ps:
	print(p.name)
```

### Documents and drafts
Documents can be fetched with document RFC Number:
```python
doc = dt.document_from_rfc("RFC9000")
```

Similarly, drafts can be fetched with draft name:
```python 
draft = dt.document_from_draft("draft-ietf-taps-interface")
```

### Group (WG/RG)
IETF/IRTF groups on DataTracker can be fetched with its acronym:
```python
rasprg = dt.group_from_acronym("rasprg")
```
