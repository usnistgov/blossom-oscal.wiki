For running XPath queries in Python scripts to assess the controls, you need to use libraries to process XML.
* Unsuccessful in using `saxonche`, empty query results
* Successful in using `lxml` but it's only compatible with XPath 1.0 (edit queries accordingly)

```python
from lxml import etree

ssp_file='blossom-oscal/.sims/acl.xml'

namespaces = {'xmlns': 'http://s3.amazonaws.com/doc/2006-03-01/'} # Define the namespace mapping, obtained from the namespace declaration in acl.xml

query = f"//xmlns:Owner/xmlns:ID/text()" # Get UUIDs of system owners in acl.xml

tree = etree.parse(ssp_file)

root = tree.getroot()

users = set(root.xpath(query, namespaces=namespaces)) # Remove duplicate UUIDs

for user in users: # Query returns a list of matches
    print(f"{user=}")
```