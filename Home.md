EsDeepPager. A elasticsearch client that can perform fast deep paging queries.  
***

This project is a client for querying deep paging data in the elasticsearch cluster. The client provides a search method that accepts parameters such as index, queryDSL, source, from, size, etc., and uses these parameters to call elasticsearch's [SearchAPI](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-your-data.html) to get data. Compared to calling the SearchAPI directly, this client's search method can use very large from and size parameters to quickly query pre-numbered data without placing too much load on the elasticsearch cluster, and does not require modifying the index's max_result_window setting.  

This client is widely applicable and easy to use. It is designed to have only one class or file, and only relies on the minimum client officially provided by elasticsearch, so it can be easily introduced into other projects for use without causing negative impacts such as class library conflicts on the project.  

# API
## search
Fast query method that allows very large from and size parameters, thus enabling fast deep pagination queries on very large datasets.  
The query algorithm used by this method has a requirement for the data to be queried: the data must be a well-ordered set. All documents to be queried by this method must have at least one unique number field. The field is numeric and can be discontinuous but not repeated. When querying, a number field must be specified as a sorting condition. If the query requires multiple sorting conditions, you can add multiple unique number fields that match the order to the index in advance.  
Reference: https://www.elastic.co/guide/en/elasticsearch/reference/current/search-your-data.html

**Method signature structure：**
```
string[] search(string index, string query, string[] source, string sort, bool asc, long from, long size)  
```
Different programming languages will make adaptive adjustments to their own type characteristics.  

**Parameter description:**    
- index  
  Type: string  
  Required: Yes  
  Description: The index name for query, can use wildcards, e.g. my-index-*. This will be placed in search request path. For lower versions of elasticsearch, it can contains type, e.g. my-index/my-type.  
  Reference: https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html  
- query  
  Type: string  
  Required: No  
  Description: Query Dsl for query, this is a json formatted string, e.g. {"match_all":{}}. This parameter will become part of the query parameter in the SearchAPI request body.  
  If not specified, the search will return all documents in the index.  
  Reference: https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html  
- source  
  Type: string array  
  Required: No  
  Description: source filter for query, e.g. ["column1", "column2", "obj1.*", "obj2.*" ]. This will be placed in the "_source" field of the request body.  
  If not specified, The query will return fields based on the default settings of the index.  
- sort  
  Type: long  
  Required: Yes  
  Description: The sort field for query, e.g. "id". This will be placed in the "sort" field of the request body.  
  In order to implement fast large from parameter query, the queried data must be a well-ordered set. All the documents to be queried must have at least one unique number field, which is a numeric type and stores the unique number of each document，The available range of the number is the entire long integer, which can be negative and discontinuous, but the number of each document must not be repeated.  
  When performing fast large from query, a unique number field must be used as sorting.  
- asc  
  Type: bool  
  Required: Yes  
  Description: Sort order of the unique number field, if true, means ascending, if false, means descending.  
- from  
  Type: long  
  Required: Yes  
  Description: Starting document offset, how many documents to skip. a non-negative number. e.g. 100000000  
  Using this client, you can use very large from parameter without changing the default max_result_window setting of the index.  
- size  
  Type: long  
  Required: Yes  
  Description: The number of hits to return. a non-negative number. e.g. 1000000  
  Using this client, you can use large value parameter without changing the default max_result_window setting of the index.  

**Return Result:**  
  A list of all documents that match the query. Each document is a json formatted string, you can choose your favorite json deserializer to parse it.  

# Usage  
## java
1. Copy DeepPageClient.java to your project. This file needs to be work in a JDK 1.8 environment or higher.  
2. Add the dependency on [Java Low Level REST Client](https://www.elastic.co/guide/en/elasticsearch/client/java-api-client/current/java-rest-low.html) to your project. This is the basic dependency for Java to access elasticsearch. If the project is already using elasticsearch, this dependency should have been added.  
```
<dependency>
  <groupId>org.elasticsearch.client</groupId>
  <artifactId>elasticsearch-rest-client</artifactId>
  <scope>provided</scope>
</dependency>
```
3. Use a JavaLowLevelRestClient instance to initialize a DeepPageClient instance. The member methods of the DeepPageClient class are thread-safe. It is recommended to create a DeepPageClient singleton for use.  
```
String scheme = "http";
String hosts = "node1:9200,node2:9200,node3:9200";

String username = "elastic";
String password = "search";
String auth = Base64.getEncoder().encodeToString((username + ":" + password).getBytes());

HttpHost[] httpHosts = Arrays.stream(hosts.split(","))
        .map(s -> s.split(":"))
        .map(s -> new HttpHost(s[0], Integer.parseInt(s[1]), scheme))
        .toArray(HttpHost[]::new);

RestClient restClient = RestClient
        .builder(httpHosts)
        .setDefaultHeaders(new Header[]{new BasicHeader("Authorization", "Basic " + auth)})
        .build();

DeepPageClient deepPageClient = new DeepPageClient(restClient);
```
4. Call the search method of the DeepPageClient instance.  
```
List<String> results = deepPageClient.search(
        "test_data_*",
        null,
        null,
        "id",
        true,
        100000000,
        10000);
```
If you do not want to use elasticsearch-rest-client in your project, you can also modify the **private String postJson(String url, String json)** method of the DeepPageClient class and use your logic to send http/https requests to the elasticsearch cluster.  
## dotnet
1. Copy DeepPageClient.cs to your project. This file needs to be work in .NET Standard 2.0.  
2. Add the dependency on [elastic-transport-net](https://github.com/elastic/elastic-transport-net) to your project. This is the basic dependency for Java to access elasticsearch. If the project is already using elasticsearch, this dependency should have been added.  
```
nuget install Elastic.Transport
```
3.  Use a Elastic.Transport.ITransport instance to initialize a DeepPageClient instance. The member methods of the DeepPageClient class are thread-safe. It is recommended to create a DeepPageClient singleton for use.  
```
string hosts = "node1:9200,node2:9200,node3:9200";
string username = "elastic";
string password = "search";

Node[] nodes = hosts.Split(',').Select(x => new Node(new Uri($"http://{x}"))).ToArray();
NodePool pool = new StaticNodePool(nodes);
TransportConfiguration settings = new TransportConfiguration(pool)
    .Authentication(new BasicAuthentication(username, password));
ITransport transport = new DistributedTransport(settings);

DeepPageClient deepPageClient = new DeepPageClient(transport);
```
4. Call the search method of the DeepPageClient instance.  
```
IEnumerable<string> result = deepPageClient.Search(
    index: "test_data_*",
    query: "{\"match_all\":{}}",
    source: ["*"],
    sort: "id",
    asc: true,
    from: 100000000,
    size: 10000    
);
```
If you do not want to use elastic-transport-net in your project, you can also modify the **private string PostJson(string url, string json)** method of the DeepPageClient class and use your logic to send http/https requests to the elasticsearch cluster.  
## python
1. Copy deep_page_client.py to your project. This class requires Python version 3.8 or higher.  
2. Adds a dependency on [elastic-transport-python](https://github.com/elastic/elastic-transport-python), which is the basic dependency for Python to access elasticsearch. If the project is already using elasticsearch, this dependency should have been added.  
```
python -m pip install elastic-transport
```
3. Initialize a DeepPageClient instance using an elastic_transport.Transport instance.  
```
schame = "http"
hosts = "node1:9200,node2:9200,node3:9200"

username = "elastic"
password = "search"

node_urls = [ f"{schame}://{username}:{password}@{host}" for host in hosts.split(",") ]
nodes = [ url_to_node_config(url) for url in node_urls ]
transport = Transport(nodes)

deepPageClient = DeepPageClient(transport)
```
4. Call the search method of the DeepPageClient instance.  
```
response = deepPageClient.search(
    "test_data_*", 
    "{\"match_all\":{}}", 
    ["*"], 
    "id", 
    True, 
    100000000, 
    10000)
```
If you do not want to use elastic-transport-net in your project, you can also modify the **def __post_json(self, url: str, body: str) -> str:** method of the DeepPageClient class and use your logic to send http/https requests to the elasticsearch cluster.  
## golang
1. Copy deep_page_client.go to your project. This file requires golang version 1.20 or higher.  
2. Adds a dependency on [elastic-transport-go](https://github.com/elastic/elastic-transport-go), which is the basic dependency for golang to access elasticsearch. If the project is already using elasticsearch, this dependency should have been added.  
```
require github.com/elastic/elastic-transport-go/v8 v8.6.0 
```
3. Initialize a DeepPageClient instance using an elastictransport.Client instance.  
```
schame := "http"
hosts := "node1:9200,node2:9200,node3:9200"

username := "elastic"
password := "search"

urls := make([]*url.URL, 0)

for _, value := range strings.Split(hosts, ",") {
	nodeUrl, _ := url.Parse(schame + "://" + value)
	urls = append(urls, nodeUrl)
}
nodeConfig := elastictransport.Config{
	URLs:     urls,
	Username: username,
	Password: password,
}

transport, _ := elastictransport.New(nodeConfig)

deepPageClient := esdeeppager.DeepPageClient{
	Transport: transport,
}
```
4. Call the Search method of the DeepPageClient instance.  
```
response = deepPageClient.Search(
	"test_data_*",
	"{\"match_all\": {}}",
	&[]string{"*"},
	"id",
	true,
	100000000,
	10000,
)
```
If you do not want to use elastic-transport-go in your project, you can also modify the func (client *DeepPageClient) postJson(url string, body string) (string, error) method of the DeepPageClient struct and use your logic to send http/https requests to the elasticsearch cluster.  
## rust
1. Copy deep_page_client.rs to your project. This file requires rust version 2021 or higher.  
2. Adds a dependency on [elasticsearch-rs](https://github.com/elastic/elasticsearch-rs), which is the official dependency for rust to access elasticsearch. If the project is already using elasticsearch, this dependency should have been added.  
```
cargo add elasticsearch 
```
3. Initialize a es_deep_pager::deep_page_client::Client instance using an elasticsearch::http::transport::Transport instance.  
```
let schame = "http";
let hosts = "node1:9200,node2:9200,node3:9200";
let username = "elastic";
let password = "search";

let conn_pool = MultiNodePool::build(schame, hosts);
let transport = TransportBuilder::new(conn_pool)
    .auth(Credentials::Basic(username.into(), password.into()))
    .build().unwrap();
let client = deep_page_client::Client(transport);
```
4. Call the Search method of the Client instance.  
```
let response = client.search(
    "test_data_*", 
    "{\"match_all\": {}}",
    Option::None, 
    "id", 
    true, 
    100000000, 
    10000).await;
```
If you do not want to use elastic-rs in your project, you can also modify the **async fn post(&self, url: &str, body: &str) -> Result<String, Error>** method of the Client struct and use your logic to send http/https requests to the elasticsearch cluster.  
## nodejs
1. Copy DeepPageClient.ts to your project. This file requires nodejs version 18 or higher.  
2. Adds a dependency on [elastic-transport-js](https://github.com/elastic/elastic-transport-js), which is the official dependency for nodejs to access elasticsearch. If the project is already using elasticsearch, this dependency should have been added.  
```
npm install @elastic/transport 
```
3. Initialize a DeepPageClient instance using an @elastic/transport{Transport} instance.  
```
var schame: string = "http";
var hosts: string = "node1:9200,node2:9200,node3:9200";

var useranme: string = "elastic";
var password: string = "search";

var pool = new ClusterConnectionPool({
    Connection: HttpConnection,
    auth: { username: useranme, password: password },
});
hosts.split(",").forEach(host => pool.addConnection(schame + "://" + host));

var transport = new Transport({
    connectionPool: pool,
});
var client = new DeepPageClient(transport);
```
4. Call the search method of the DeepPageClient instance. 
```
var response = await client.search(
    "test_data_*", 
    "{\"match_all\": {}}",
    ["*"],
    "id",
    true,
    100000000,
    10000
);
```
If you do not want to use elastic-rs in your project, you can also modify the **private async postJson (path: string, body: string)** method of the DeepPageClient class and use your logic to send http/https requests to the elasticsearch cluster.  