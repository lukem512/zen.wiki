To customise Zen you must edit the [configuration file](Configuration file). This file allows you to specify a name for your platform, the name of your organisation and your contact details, various secret strings, the pages to display and the dictionary of terms to use.

A simple configuration is given below for a platform studying *soccer practise*. This includes details of the organisation, a name and modifications to the dictionary.

```
name: 'Soccer+',
organisation: 'Soccer Plus',
email: 'contact@soccerplus.com',
dictionary: {
  action: {
    noun: {
	singular: 'soccer',
	plural: 'soccer'
    },
    verb: {
      present: 'play soccer',
      past: 'played soccer',
	presentParticiple: 'playing soccer'
    }
  },
  fulfilment: {
    noun: {
	singular: 'practice',
	plural: 'practices'
    },
    verb: {
      present: 'practise',
	past: 'practised'
    }
  }
}
```

A minimum configuration for a production-ready study *must* include an admin username and password and a `tokenSecret`.

The configuration must also include a valid MongoDB database URI. This can be installed locally or on another machine.