# XMI

[![Nightly](https://github.com/OpenPonk/xmi/actions/workflows/nightly.yml/badge.svg)](https://github.com/OpenPonk/xmi/actions/workflows/nightly.yml) [![Coverage Status](https://coveralls.io/repos/github/OpenPonk/xmi/badge.svg?branch=master)](https://coveralls.io/github/OpenPonk/xmi?branch=master)

Mapping library between XML documents and XMI serialization object graphs based on OMG's [XMI 2.5.1 specification](https://www.omg.org/spec/XMI/2.5.1/).

![XMI serialization model](figures/xmi-serialization-model.png)

For reading XMI into UML models (and vice versa), see [`OpenPonk/uml-xmi`](https://github.com/OpenPonk/uml-xmi).

## Installation

See [openponk.org/#direct-installation](https://openponk.org/#direct-installation) for the supported Pharo version.

```smalltalk
Metacello new
	baseline: 'OpenPonkXMI';
	repository: 'github://OpenPonk/xmi';
	load.
```

## Basic Usage

### Reading

Reading an XML string/stream or URL:

```smalltalk
root := OPXMIReader readFrom: aReadStream.
root := OPXMIReader readFromUrl: 'http://www.omg.org/spec/XMI/20131001/XMI-model.xmi'.
```

### Writing

An XMI graph can be converted back into an XML string:

```smalltalk
inXml := (ZnEasy get: 'http://www.omg.org/spec/UML/20131001/PrimitiveTypes.xmi') entity contents.
xmiGraph := OPXMIReader readFrom: inXml readStream.
outXml := OPXMIWriter writeToString: xmiGraph.
```

![Reading XMI from URL](figures/fromUrl.png)

## Advanced Usage

### Element References

A reference element (string) in the XML is converted into a direct object reference to the target element.

![Element references](figures/reference.png)

### HREF Resolution

XMI supports referencing other elements in the same document (`xmi:idref` and `attribute="idRef"` are handled automatically) as well as across documents via a mapping dictionary.

`AA.xmi`

```xml
<container>
	<aaItem xmi:id="AAX">
		<bee href="BB.xmi#BBX" />
	</aaItem>
</container>
```

`BB.xmi`

```xml
<container>
	<bbItem xmi:id="BBX" />
</container>
```

**Note:** *The key of the mapping must equal the referenced URI.*

```smalltalk
"the order doesn't matter"
mapping := Dictionary
	with: 'AA.xmi' -> 'AA.xmi' asFileReference contents
	with: 'BB.xmi' -> 'BB.xmi' asFileReference contents.
resultMapping := OPXMIReader readFromMapping: mapping.

aaItem := (resultMapping at: 'AA.xmi') containedItems first.
bbItem := (resultMapping at: 'BB.xmi') containedItems first.
self assert: aaItem containedItems second referencedElement equals: bbItem.
```

## Documentation

Part of the [OpenPonk](https://openponk.org) platform. For architecture, the repository catalog, and contributing guidelines, see [`OpenPonk/.github`](https://github.com/OpenPonk/.github/blob/main/profile/README.md).
