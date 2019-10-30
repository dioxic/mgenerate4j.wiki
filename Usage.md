## Standalone

```
Usage: mgenerate [-h] [--debug] [-n=<number>] [-o=<output>] TEMPLATE
      TEMPLATE            template file path
      --debug             debug logging
  -h, --help              display a help message
  -n, --number=<number>   number of documents to generate (default: 10)
  -o, --out=<output>      output file path
```

```
java -jar mgenerate.jar template.json
```

## Library

```java
MongoClientSettings mcs = MongoClientSettings.builder()
        .codecRegistry(MgenDocumentCodec.getCodecRegistry())
        .build();

MongoCollection<Template> collection = MongoClients.create(mcs)
        .getDatabase("test")
        .getCollection("mgen", Template.class);

Template template = Template.from("c:\\tmp\\mongo.json");

collection.insertOne(template);
collection.insertOne(template);
collection.insertOne(template);
```

This will result in 3 _different_ documents being inserted as template resolution is performed during encoding.

#### Example

Template:
```json
{ "name": "$name", "age": "$age", "emails": { "$array": { "of": "$email", "number": 2} } }
```

Results:
```json
{"name": "Jeffery Dooley", "age": 71, "emails": ["daisy.monahan@hotmail.com", "jacey.bauch@hotmail.com"]}
{"name": "Durward Morar", "age": 3, "emails": ["osborne.kassulke@hotmail.com", "amparo.stokes@gmail.com"]}
{"name": "Reyes Cartwright", "age": 42, "emails": ["candida.macejkovic@hotmail.com", "kasey.vandervort@yahoo.com"]}
```

### Fast Loading

Since mgenerate4j is thread-safe you can use concurrency to get faster load times. The most succinct way to do this is to use the MongoDB async driver in combination with a reactive framework (e.g. project reactor).

The following code will insert 1,000,000 documents in batches of 1000 using 4 threads.

```java
MongoClientSettings mcs = MongoClientSettings.builder()
        .codecRegistry(MgenDocumentCodec.getCodecRegistry())
        .build();

MongoCollection<Template> collection = MongoClients.create(mcs)
        .getDatabase("test")
        .getCollection("mgen", Template.class);

Template template = Template.from("c:\\tmp\\mongo.json");

InsertManyOptions options = new InsertManyOptions();
options.ordered(false);

Flux.range(0, 1000000)
        .map(i -> template)
        .buffer(1000)
        .flatMap(batch -> collection.insertMany(batch, options), 4)
        .blockLast();
```