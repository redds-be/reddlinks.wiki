# reddlinks

Package main is the package that will drive the program.

## Index

- [Variables](<#variables>)
- [func main\(\)](<#main>)


## Variables

<a name="embeddedStatic"></a>embeddedStatic is the variable that will hold the assets within the binary.

```go
var embeddedStatic embed.FS
```

<a name="version"></a>version is a variable for the version set by ldflags.

```go
var version string
```

<a name="main"></a>
## func [main](<https://github.com/redds-be/reddlinks/blob/main/main.go#L51>)

```go
func main()
```

main function drives the application.

It starts by loading the environnement variables using [env.GetEnv](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/env/#GetEnv>), then it connects to the dabaase using [database.DBConnect](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/database/#DBConnect>) and creates the links table using [database.CreateLinksTable](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/database/#CreateLinksTable>), following that, the env vars and the database are gathered into a configuration struct [utils.Configuration](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/utils/#Configuration>). It starts a go routines that calls [utils.CollectGarbage](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/utils/#CollectGarbage>) inside an infinite loop with a sleep period defines in the config. Following that, HTML templates stored in \[embeddedStatic\] \(containing the 'static/' dir\) are parsed using [template.Must](<https://pkg.go.dev/html/template/#Must>). At then end, an adapter for the internal HTTP package is created using [http.NewAdapter](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/http/#NewAdapter>), lastly, the HTTP server gets started using [http.Run](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/http/#Run>).

# database

Package database is used to handle the database connection and queries.

## Index

- [func CreateLink\(database \*sql.DB, identifier uuid.UUID, createdAt time.Time, expireAt time.Time, url, short, password string\) error](<#CreateLink>)
- [func CreateLinksTable\(database \*sql.DB, dbType string, maxShort int\) error](<#CreateLinksTable>)
- [func DBConnect\(dbType, dbURL, dbUser, dbPass, dbHost, dbPort, dbName string\) \(\*sql.DB, error\)](<#DBConnect>)
- [func GetHashByShort\(db \*sql.DB, short string\) \(string, error\)](<#GetHashByShort>)
- [func GetURLByShort\(db \*sql.DB, short string\) \(string, error\)](<#GetURLByShort>)
- [func GetURLInfo\(db \*sql.DB, short string\) \(string, time.Time, time.Time, error\)](<#GetURLInfo>)
- [func RemoveExpiredLinks\(db \*sql.DB\) error](<#RemoveExpiredLinks>)
- [func updateLinksTable\(database \*sql.DB, dbType string, maxShort int\) error](<#updateLinksTable>)


<a name="CreateLink"></a>
## func [CreateLink](<https://github.com/redds-be/reddlinks/blob/main/internal/database/links.go#L110-L116>)

```go
func CreateLink(database *sql.DB, identifier uuid.UUID, createdAt time.Time, expireAt time.Time, url, short, password string) error
```

CreateLink inserts a link entry in the links table.

An SQL statement is prepared, it will insert a record into the links table giving a uuid, a creation time, an expiration time, a url, a short and a password.

<a name="CreateLinksTable"></a>
## func [CreateLinksTable](<https://github.com/redds-be/reddlinks/blob/main/internal/database/links.go#L31>)

```go
func CreateLinksTable(database *sql.DB, dbType string, maxShort int) error
```

CreateLinksTable creates the links table in the database.

An SQL statement is prepared using the max short length as the max for the short column, the statement is then executed which should create the links table if it doesn't exist.

<a name="DBConnect"></a>
## func [DBConnect](<https://github.com/redds-be/reddlinks/blob/main/internal/database/database.go#L33>)

```go
func DBConnect(dbType, dbURL, dbUser, dbPass, dbHost, dbPort, dbName string) (*sql.DB, error)
```

DBConnect returns a pointer to a database connection.

It connects to the database using [sql.Open](<https://pkg.go.dev/database/sql/#Open>) with the database type and the connection string, it then tests the connection before returning it.

<a name="GetHashByShort"></a>
## func [GetHashByShort](<https://github.com/redds-be/reddlinks/blob/main/internal/database/links.go#L145>)

```go
func GetHashByShort(db *sql.DB, short string) (string, error)
```

GetHashByShort gets a hash from a link entry by its value of the short column.

<a name="GetURLByShort"></a>
## func [GetURLByShort](<https://github.com/redds-be/reddlinks/blob/main/internal/database/links.go#L136>)

```go
func GetURLByShort(db *sql.DB, short string) (string, error)
```

GetURLByShort gets the URL associated to the given short.

<a name="GetURLInfo"></a>
## func [GetURLInfo](<https://github.com/redds-be/reddlinks/blob/main/internal/database/links.go#L125>)

```go
func GetURLInfo(db *sql.DB, short string) (string, time.Time, time.Time, error)
```

GetURLInfo gets a link entry from the links table by its value of the short column.

<a name="RemoveExpiredLinks"></a>
## func [RemoveExpiredLinks](<https://github.com/redds-be/reddlinks/blob/main/internal/database/links.go#L154>)

```go
func RemoveExpiredLinks(db *sql.DB) error
```

RemoveExpiredLinks removes an expired link entry from the links table.

<a name="updateLinksTable"></a>
## func [updateLinksTable](<https://github.com/redds-be/reddlinks/blob/main/internal/database/links.go#L54>)

```go
func updateLinksTable(database *sql.DB, dbType string, maxShort int) error
```

updateLinksTable updates some values of the links table, used to be able to change the max short length and to not break compatibility with older databases.

# env

Package env is used to get and check env variables from .env or exported env variables.

## Index

- [Variables](<#variables>)
- [type Env](<#Env>)
  - [func GetEnv\(envFile string\) Env](<#GetEnv>)
  - [func \(env Env\) EnvCheck\(\) error](<#Env.EnvCheck>)


## Variables

<a name="ErrEmpty"></a>Define all the errors for the env package.

ErrEmpty defines an error for empty variables, ErrRead defines an error for variables that couldn't be read, ErrNotChecked defines an error for variables where a value couldn't be checked, ErrInvalid defines an error for variables where a value is invalid, ErrInvalidOrUnsupported defines an error for variables where a value is either invalid or unsupported, ErrNullOrNegative defines an error for variables where a value is either null or negative, ErrNegative defines an error for variables where a value is negative, ErrSuperior defines an error for variables where a value can't be superior to another one, ErrInferior defines an error for variables where a value can't be inferior to another one.

```go
var (
    ErrEmpty                = errors.New("can't be empty")
    ErrRead                 = errors.New("couldn't be read")
    ErrNotChecked           = errors.New("couldn't be checked")
    ErrInvalid              = errors.New("is invalid")
    ErrInvalidOrUnsupported = errors.New("is invalid or unsupported")
    ErrNullOrNegative       = errors.New("can't be null or negative")
    ErrNegative             = errors.New("can't be negative")
    ErrSuperior             = errors.New("can't be superior to")
    ErrInferior             = errors.New("can't be inferior to")
)
```

<a name="Env"></a>
## type [Env](<https://github.com/redds-be/reddlinks/blob/main/internal/env/get_env.go#L46-L63>)

Env defines a structure for the env variables.

AddrAndPort refers to the listening address and port of the instance, InstanceName refers to the name of the instance, InstanceURL refers to the URL of the instance, DBType refers to the type of the database \(postgres or sqlite\), DBURL refers to the connection string for the database, ContactEmail refers to the admin's contact email, TimeBetweenCleanups refers to the time between garbage collections, DefaultLength refers to the default length of generated strings for a short URL, DefaultMaxLength refers to the maximum length of generated strings for a short URL, DefaultMaxCustomLength refers to the maximum length of custom strings for a short URL, DefaultExpiryTime refers to the default expiry time of links records.

```go
type Env struct {
    AddrAndPort            string
    InstanceName           string
    InstanceURL            string
    DBType                 string
    DBUser                 string
    DBPass                 string
    DBHost                 string
    DBPort                 string
    DBName                 string
    DBURL                  string
    ContactEmail           string
    TimeBetweenCleanups    int
    DefaultLength          int
    DefaultMaxLength       int
    DefaultMaxCustomLength int
    DefaultExpiryTime      int
}
```

<a name="GetEnv"></a>
### func [GetEnv](<https://github.com/redds-be/reddlinks/blob/main/internal/env/get_env.go#L152>)

```go
func GetEnv(envFile string) Env
```

GetEnv returns the env variables read from .env or from exported env variables.

It checks if there's an env file in the working directory, if not, it assumes env variables are exported. For each needed env variables, they are read using [os.Getenv](<https://pkg.go.dev/os/#Getenv>), if they are mendatory and not present, the program exits. Since they all are read as string, those that need to be integers are converted using [strconv.Atoi](<https://pkg.go.dev/strconv/#Atoi>). In the end, the env variables are gathered into a [env.Env](<#Env>) struct and checked using env.EnvCheck.

<a name="Env.EnvCheck"></a>
### func \(Env\) [EnvCheck](<https://github.com/redds-be/reddlinks/blob/main/internal/env/get_env.go#L76>)

```go
func (env Env) EnvCheck() error
```

EnvCheck checks the values of the Env struct.

InstanceName is checked for emptyness, InstanceURL is checked with a regexp for having http/https and trailing '/', DBType is checked for being either 'postgres' or 'sqlite' with a regexp, TimeBetweenCleanups is checked for being positive, DefaultLength is checked for being positive and not being superior to DefaultMaxLength, DefaultMaxCustomLength is checked for being positive and not being superior to DefaultMaxLength, DefaultMaxLength is checked for being positive, being superior or equal to DefaultLength and DefaultMaxCustomLength and for being inferior to 8000 DefaultExpiryTime is checked for being null or positive.

# http

Package http listen and serves clients using its handlers, there is a set of handlers for the REST API and a set of handlers for the front\-facing website.

## Index

- [Variables](<#variables>)
- [func HandlerReadiness\(writer http.ResponseWriter, \_ \*http.Request\)](<#HandlerReadiness>)
- [func RenderTemplate\(writer http.ResponseWriter, tmpl string, pageParams \*PageParameters, code int, locale utils.PageLocaleTl\)](<#RenderTemplate>)
- [type Configuration](<#Configuration>)
  - [func NewAdapter\(configuration utils.Configuration\) Configuration](<#NewAdapter>)
  - [func \(conf Configuration\) APICreateLink\(writer http.ResponseWriter, req \*http.Request\)](<#Configuration.APICreateLink>)
  - [func \(conf Configuration\) APIRedirectToURL\(writer http.ResponseWriter, req \*http.Request\)](<#Configuration.APIRedirectToURL>)
  - [func \(conf Configuration\) FrontAskForPassword\(writer http.ResponseWriter, req \*http.Request, infoRequest bool\)](<#Configuration.FrontAskForPassword>)
  - [func \(conf Configuration\) FrontErrorPage\(writer http.ResponseWriter, req \*http.Request, code int, errMsg string, url string\)](<#Configuration.FrontErrorPage>)
  - [func \(conf Configuration\) FrontHandlerAdd\(writer http.ResponseWriter, req \*http.Request\)](<#Configuration.FrontHandlerAdd>)
  - [func \(conf Configuration\) FrontHandlerMainPage\(writer http.ResponseWriter, req \*http.Request\)](<#Configuration.FrontHandlerMainPage>)
  - [func \(conf Configuration\) FrontHandlerPrivacyPage\(writer http.ResponseWriter, req \*http.Request\)](<#Configuration.FrontHandlerPrivacyPage>)
  - [func \(conf Configuration\) FrontHandlerRedirectToURL\(writer http.ResponseWriter, req \*http.Request\)](<#Configuration.FrontHandlerRedirectToURL>)
  - [func \(conf Configuration\) FrontHandlerURLInfo\(writer http.ResponseWriter, req \*http.Request, short string\)](<#Configuration.FrontHandlerURLInfo>)
  - [func \(conf Configuration\) RespondWithError\(writer http.ResponseWriter, req \*http.Request, code int, errMsg string\)](<#Configuration.RespondWithError>)
  - [func \(conf Configuration\) Run\(\) error](<#Configuration.Run>)
- [type PageParameters](<#PageParameters>)


## Variables

<a name="Templates"></a>Templates is a global variables for the HTML templates.

```go
var Templates *template.Template //nolint:gochecknoglobals
```

<a name="HandlerReadiness"></a>
## func [HandlerReadiness](<https://github.com/redds-be/reddlinks/blob/main/internal/http/handler_readiness.go#L26>)

```go
func HandlerReadiness(writer http.ResponseWriter, _ *http.Request)
```

HandlerReadiness sends a positive JSON response to indicate its readiness.

<a name="RenderTemplate"></a>
## func [RenderTemplate](<https://github.com/redds-be/reddlinks/blob/main/internal/http/handler_front.go#L82-L88>)

```go
func RenderTemplate(writer http.ResponseWriter, tmpl string, pageParams *PageParameters, code int, locale utils.PageLocaleTl)
```

RenderTemplate renders the templates using a given PageParameters struct.

It starts by setting the appropriate headers using [http.Header.Set](<https://pkg.go.dev/net/http/#Header.Set>) and [http.WriteHeader](<https://pkg.go.dev/net/http/#WriteHeader>), then the requested template is rendered using a given page struct using [template.ExecuteTemplate](<https://pkg.go.dev/html/template/#ExecuteTemplate>).

<a name="Configuration"></a>
## type [Configuration](<https://github.com/redds-be/reddlinks/blob/main/internal/http/server.go#L32>)

Configuration redefines [utils.Configuration](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/utils/#Configuration>) to be used for methods within the package.

```go
type Configuration utils.Configuration
```

<a name="NewAdapter"></a>
### func [NewAdapter](<https://github.com/redds-be/reddlinks/blob/main/internal/http/server.go#L36>)

```go
func NewAdapter(configuration utils.Configuration) Configuration
```

NewAdapter returns a configuration to be used by Run and the handlers. Check [utils.Configuration](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/utils/#Configuration>) to know about these fields.

<a name="Configuration.APICreateLink"></a>
### func \(Configuration\) [APICreateLink](<https://github.com/redds-be/reddlinks/blob/main/internal/http/handler_api.go#L183-L186>)

```go
func (conf Configuration) APICreateLink(writer http.ResponseWriter, req *http.Request)
```

APICreateLink creates a link entry in the database using given json parameters.

It firsts decodes the JSON payload from the client using [utils.DecodeJSON](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/utils/#DecodeJSON>), hen creates an adapter for links using [links.NewAdapter](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/links/#NewAdapter>) then calls [links.CreateLink](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/links/#CreateLink>) to create a link entry giving it the deocded params, the information is then formatted and returned to the client with two versions, [links.PassJSONLink](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/links/#PassJSONLink>) if there's a password and [links.SimpleJSONLink](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/links/#SimpleJSONLink>) if there's not a password.

<a name="Configuration.APIRedirectToURL"></a>
### func \(Configuration\) [APIRedirectToURL](<https://github.com/redds-be/reddlinks/blob/main/internal/http/handler_api.go#L45-L48>)

```go
func (conf Configuration) APIRedirectToURL(writer http.ResponseWriter, req *http.Request)
```

APIRedirectToURL redirects the client to the URL corresponding to given shortened link.

It first starts by getting the short from the request \(GET /\{short\}\), then it checks if there's a '\+' at the end, meaning an info request. If it is, the '\+' is trimmed and then its password's hash using [database.GetHashByShort](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/database/#GetHashByShort>), if there is one, it firsts checks if there's a json payload to get a password from, if not, redirect to /access handled by FrontAskForPassword which is going to ask for a password using a form. Once the JSON payload is decoded using [utils.DecodeJSON](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/utils/#DecodeJSON>), if there's a password, its hash will be compared to the hash corresponding to the short using [argon2id.ComparePasswordAndHash](<https://pkg.go.dev/github.com/alexedwards/argon2id/#ComparePasswordAndHash>), if it's the case, if it's an info request, the information associated with the URL is sent to the client, without redirection, if not, the client will be redirected. If there's no hash associated with the short, if it's an info request, the information associated with the URL is sent to the client, without redirection, if not, the client will be redirected.

<a name="Configuration.FrontAskForPassword"></a>
### func \(Configuration\) [FrontAskForPassword](<https://github.com/redds-be/reddlinks/blob/main/internal/http/handler_front.go#L288>)

```go
func (conf Configuration) FrontAskForPassword(writer http.ResponseWriter, req *http.Request, infoRequest bool)
```

FrontAskForPassword asks for a password to access a given shortened link.

<a name="Configuration.FrontErrorPage"></a>
### func \(Configuration\) [FrontErrorPage](<https://github.com/redds-be/reddlinks/blob/main/internal/http/handler_front.go#L115-L121>)

```go
func (conf Configuration) FrontErrorPage(writer http.ResponseWriter, req *http.Request, code int, errMsg string, url string)
```

FrontErrorPage returns an error page to the user using a given code and message with [RenderTemplate](<#RenderTemplate>).

<a name="Configuration.FrontHandlerAdd"></a>
### func \(Configuration\) [FrontHandlerAdd](<https://github.com/redds-be/reddlinks/blob/main/internal/http/handler_front.go#L194-L197>)

```go
func (conf Configuration) FrontHandlerAdd(writer http.ResponseWriter, req *http.Request)
```

FrontHandlerAdd displays the information about the newly added link to the user.

It starts by gathering the form values given by the front page into a [utils.Parameters](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/utils/#Parameters>) struct, it then creates an adapter for links using [links.NewAdapter](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/links/#NewAdapter>) then calls [links.CreateLink](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/links/#CreateLink>) to create a link entry giving it the deocded params, the information is then formatted and returned to the client on a web page.

<a name="Configuration.FrontHandlerMainPage"></a>
### func \(Configuration\) [FrontHandlerMainPage](<https://github.com/redds-be/reddlinks/blob/main/internal/http/handler_front.go#L141>)

```go
func (conf Configuration) FrontHandlerMainPage(writer http.ResponseWriter, req *http.Request)
```

FrontHandlerMainPage displays the main page with a form used to shorten a link.

An expiry date is created by adding DefaultExpiryTime to now, this date will be used as the default expiry date in the form.

<a name="Configuration.FrontHandlerPrivacyPage"></a>
### func \(Configuration\) [FrontHandlerPrivacyPage](<https://github.com/redds-be/reddlinks/blob/main/internal/http/handler_front.go#L172>)

```go
func (conf Configuration) FrontHandlerPrivacyPage(writer http.ResponseWriter, req *http.Request)
```

FrontHandlerPrivacyPage displays the Privacy Policy page.

<a name="Configuration.FrontHandlerRedirectToURL"></a>
### func \(Configuration\) [FrontHandlerRedirectToURL](<https://github.com/redds-be/reddlinks/blob/main/internal/http/handler_front.go#L356-L359>)

```go
func (conf Configuration) FrontHandlerRedirectToURL(writer http.ResponseWriter, req *http.Request)
```

FrontHandlerRedirectToURL redirects the client to the URL corresponding to given shortened link.

It starts by getting the hash of the short using [database.GetHashByShort](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/database/#GetHashByShort>), then it gets the password from \[FrontAskForPassword\], it then compares the hash of the given password with the short's hash using [argon2id.ComparePasswordAndHash](<https://pkg.go.dev/github.com/alexedwards/argon2id/#ComparePasswordAndHash>), if the password matches, it uses [database.GetURLByShort](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/database/#GetURLByShort>) to get the URL to redirect to before redirect to said URL.

<a name="Configuration.FrontHandlerURLInfo"></a>
### func \(Configuration\) [FrontHandlerURLInfo](<https://github.com/redds-be/reddlinks/blob/main/internal/http/handler_front.go#L317>)

```go
func (conf Configuration) FrontHandlerURLInfo(writer http.ResponseWriter, req *http.Request, short string)
```

FrontHandlerURLInfo displays basic information about a given short.

<a name="Configuration.RespondWithError"></a>
### func \(Configuration\) [RespondWithError](<https://github.com/redds-be/reddlinks/blob/main/internal/http/handler_api.go#L277>)

```go
func (conf Configuration) RespondWithError(writer http.ResponseWriter, req *http.Request, code int, errMsg string)
```

RespondWithError sends an appropriate error response to the client based on the Accept header in the request. If the Accept header contains "text/html", it renders an HTML error page using FrontErrorPage. Otherwise, it responds with a JSON error using json.RespondWithError.

Parameters:

- writer: The http.ResponseWriter to write the response to
- req: The incoming HTTP request
- code: The HTTP status code to return
- errMsg: The error message to display

<a name="Configuration.Run"></a>
### func \(Configuration\) [Run](<https://github.com/redds-be/reddlinks/blob/main/internal/http/server.go#L71>)

```go
func (conf Configuration) Run() error
```

Run starts configures the HTTP server and starts listening and serving.

It starts by setting constants for the timeouts, after that, a filesystem is created for the assets, followed by the creation of a file server using the new filesystem. It is followed by the creation of a multiplexer which will handle the endpoints. GET /assets/ if for serving the assets, GET /status calls [HandlerReadiness](<#HandlerReadiness>) for health check, POST /add calls FrontHandlerAdd, which creates a link and displays the information in a browser, POST /access calls FrontHandlerRedirectToURL, which is used to access a password protected link, GET /privacy calls FrontHandlerPrivacyPage, which is used to display the privacy policy, GET / calls FrontHandlerMainPage, which is used to serve a form to shorten a link, GET /\{short\} calls APIRedirectToURL, which is used to access a url based on the give short, POST / calls APICreateLink, which is used to create a link record in the database. After the multiplexer is configured, the HTTP server needs to be configured with the address and port, the timeouts constants and the multiplexer as the handler. After the configuration is set, [http.ListenAndServe](<https://pkg.go.dev/net/http/#ListenAndServe>) is called.

<a name="PageParameters"></a>
## type [PageParameters](<https://github.com/redds-be/reddlinks/blob/main/internal/http/handler_front.go#L55-L76>)

PageParameters defines the structure of what can be displayed on a page.

InstanceTitle is the title of the instance, InstanceURL is the URL of the instance, ShortenedLink is the shortened URL, Short is the short path linked to the URL, URL is the URL to be shortened, ExpireAt is the formatted date of expiration of a link, Password is the password used by the user to create a link, Error is an error message, AddInfo is an information to be displayed to the user after link creation, Version is the version of reddlinks used by this instance, DefaultShortLength refers to the default length of generated strings for a short URL, DefaultMaxShortLength refers to the maximum length of generated strings for a short URL, DefaultMaxCustomLength refers to the maximum length of custom strings for a short URL, DefaultExpiryTime refers to the default expiry time of links records, DefaultExpiryDate refers to the default expiry date, ContactEmail refers to an optional admin contact email.

```go
type PageParameters struct {
    InstanceTitle          string
    InstanceURL            string
    ShortenedLink          string
    ShortenedQR            string
    Short                  string
    URL                    string
    ExpireAt               string
    Password               string
    Error                  string
    AddInfo                string
    Version                string
    DefaultShortLength     int
    DefaultMaxShortLength  int
    DefaultMaxCustomLength int
    DefaultExpiryDate      string
    ContactEmail           string
    InfoRequest            string
    DstURL                 string
    CreationDate           string
    ExpirationDate         string
}
```

# json

```go
import "command-line-arguments"
```

Package json provides utilities for handling JSON HTTP responses.

## Index

- [Variables](<#variables>)
- [func RespondWithError\(writer http.ResponseWriter, code int, msg string\)](<#RespondWithError>)
- [func RespondWithJSON\(writer http.ResponseWriter, code int, payload interface\{\}\)](<#RespondWithJSON>)
- [type ErrResponse](<#ErrResponse>)
- [type InfoResponse](<#InfoResponse>)


## Variables

<a name="bufferPool"></a>bufferPool creates a sync.Pool for reusing byte buffers during JSON marshaling.

```go
var bufferPool = sync.Pool{
    New: func() interface{} {

        return new(bytes.Buffer)
    },
}
```

<a name="RespondWithError"></a>
## func [RespondWithError](<https://github.com/redds-be/reddlinks/blob/main/internal/json/json.go#L41>)

```go
func RespondWithError(writer http.ResponseWriter, code int, msg string)
```

RespondWithError sends a standardized error response to the client. It formats the error message with the HTTP status code and sends it as JSON.

Parameters:

- writer: The HTTP response writer to send the response through
- code: The HTTP status code to return
- msg: The error message to include in the response

<a name="RespondWithJSON"></a>
## func [RespondWithJSON](<https://github.com/redds-be/reddlinks/blob/main/internal/json/json.go#L51>)

```go
func RespondWithJSON(writer http.ResponseWriter, code int, payload interface{})
```

RespondWithJSON marshals the provided payload into JSON and sends it to the client.

Parameters:

- writer: The HTTP response writer to send the response through
- code: The HTTP status code to return
- payload: The data structure to marshal and send as JSON

<a name="ErrResponse"></a>
## type [ErrResponse](<https://github.com/redds-be/reddlinks/blob/main/internal/json/json.go#L22-L24>)

ErrResponse defines a standardized structure for error messages.

```go
type ErrResponse struct {
    Error string `json:"error"`
}
```

<a name="InfoResponse"></a>
## type [InfoResponse](<https://github.com/redds-be/reddlinks/blob/main/internal/json/json.go#L27-L32>)

InfoResponse defines the structure for URL shortener information responses.

```go
type InfoResponse struct {
    DstURL    string `json:"dstUrl"`    // The destination URL that the short URL redirects to
    Short     string `json:"short"`     // The shortened URL identifier
    CreatedAt string `json:"createdAt"` // Timestamp when the shortened URL was created
    ExpiresAt string `json:"expiresAt"` // Timestamp when the shortened URL will expire
}
```

# links

Package links handles links.

## Index

- [type Configuration](<#Configuration>)
  - [func NewAdapter\(configuration utils.Configuration\) Configuration](<#NewAdapter>)
  - [func \(conf Configuration\) CreateLink\(params utils.Parameters, locale utils.PageLocaleTl\) \(Link, int, string, string\)](<#Configuration.CreateLink>)
- [type Link](<#Link>)
- [type PassJSONLink](<#PassJSONLink>)
- [type SimpleJSONLink](<#SimpleJSONLink>)


<a name="Configuration"></a>
## type [Configuration](<https://github.com/redds-be/reddlinks/blob/main/internal/links/links.go#L69>)

Configuration redefines [utils.Configuration](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/utils/#Configuration>) to be used for methods within the package.

```go
type Configuration utils.Configuration
```

<a name="NewAdapter"></a>
### func [NewAdapter](<https://github.com/redds-be/reddlinks/blob/main/internal/links/links.go#L73>)

```go
func NewAdapter(configuration utils.Configuration) Configuration
```

NewAdapter returns a configuration to be used by the link handling functions. Check [utils.Configuration](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/utils/#Configuration>) to know about these fields.

<a name="Configuration.CreateLink"></a>
### func \(Configuration\) [CreateLink](<https://github.com/redds-be/reddlinks/blob/main/internal/links/links.go#L100-L102>)

```go
func (conf Configuration) CreateLink(params utils.Parameters, locale utils.PageLocaleTl) (Link, int, string, string)
```

CreateLink returns a [Link](<#Link>) struct along with an HTTP code, optional information and an optional error code.

It checks using a regexp if the URL from the payload has http/https as its protocol, it then checks the expiration time, if there is none, DefaultExpiryTime will be added to now, if there's one, the time will be parsed using [atp.ParseDuration](<https://pkg.go.dev/gitlab.gnous.eu/ada/atp/#ParseDuration>) and this time will be added to now. If there's a specific expiration date provided, it will be used in priority. The length provided will be checked and fixed according to min and max settings. the custom path provided will be checked if there's one, endpoints and some characters are blacklisted, if the path exceeds the length of DefaultMaxCustomLength, it will be trimmed. If there's no custom path provided, a random one will be generated using either DefaultShortLength or the provided length with [utils.GenStr](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/utils/#GenStr>). If there's a password provided, it will be hashed using [argon2id.CreateHash](<https://pkg.go.dev/github.com/alexedwards/argon2id/#CreateHash>). After all is done, a link entry will be created in the database using [database.CreateLink](<https://pkg.go.dev/github.com/redds-be/reddlinks/internal/database/#CreateLink>). If there's an error when creating a link entry using a generated short, it will be re\-generated again and again until it works.

<a name="Link"></a>
## type [Link](<https://github.com/redds-be/reddlinks/blob/main/internal/links/links.go#L38-L42>)

Link defines the structure of a link entry.

ExpireAt is the date at which the link will expire, URL is the original URL, Short is the shortened path.

```go
type Link struct {
    ExpireAt time.Time `json:"expireAt"`
    URL      string    `json:"url"`
    Short    string    `json:"short"`
}
```

<a name="PassJSONLink"></a>
## type [PassJSONLink](<https://github.com/redds-be/reddlinks/blob/main/internal/links/links.go#L61-L66>)

PassJSONLink Link defines the structure of a link entry that will be served to the client in json.

ShortenedLink is the full shortened link, Password is the password needed to access the url, ExpireAt is the formatted date at which the link will expire, URL is the original URL.

```go
type PassJSONLink struct {
    ShortenedLink string `json:"shortenedLink"`
    Password      string `json:"password"`
    ExpireAt      string `json:"expireAt"`
    URL           string `json:"url"`
}
```

<a name="SimpleJSONLink"></a>
## type [SimpleJSONLink](<https://github.com/redds-be/reddlinks/blob/main/internal/links/links.go#L49-L53>)

SimpleJSONLink defines the structure of a link entry that will be served to the client in json.

ShortenedLink is the full shortened link, ExpireAt is the formatted date at which the link will expire, URL is the original URL.

```go
type SimpleJSONLink struct {
    ShortenedLink string `json:"shortenedLink"`
    ExpireAt      string `json:"expireAt"`
    URL           string `json:"url"`
}
```

# utils

Package utils implements functions and structs that does not need their own package.

## Index

- [Variables](<#variables>)
- [func GenStr\(length int, charset string\) \(string, error\)](<#GenStr>)
- [func GetLocales\(customLocalesDir string, embeddedStatic embed.FS\) \(map\[string\]PageLocaleTl, map\[string\]bool, error\)](<#GetLocales>)
- [func IsURL\(supposedURL string\) error](<#IsURL>)
- [func TextToB64QR\(content string\) \(string, error\)](<#TextToB64QR>)
- [func processLocaleFiles\(localeFileList \[\]os.DirEntry, customLocalesDir string, embeddedStatic embed.FS\) \(map\[string\]PageLocaleTl, map\[string\]bool, error\)](<#processLocaleFiles>)
- [type Configuration](<#Configuration>)
  - [func \(conf Configuration\) CollectGarbage\(\) error](<#Configuration.CollectGarbage>)
- [type PageLocaleTl](<#PageLocaleTl>)
  - [func GetLocale\(req \*http.Request, locales map\[string\]PageLocaleTl, supportedLocales map\[string\]bool\) PageLocaleTl](<#GetLocale>)
- [type Parameters](<#Parameters>)
  - [func DecodeJSON\(req \*http.Request\) \(Parameters, error\)](<#DecodeJSON>)
- [type emptyCloser](<#emptyCloser>)
  - [func \(emptyCloser\) Close\(\) error](<#emptyCloser.Close>)
- [type localeResult](<#localeResult>)
  - [func readLocaleFile\(localeFile os.DirEntry, customLocalesDir string, embeddedStatic embed.FS\) localeResult](<#readLocaleFile>)


## Variables

<a name="ErrInvalidURLScheme"></a>

```go
var (
    // ErrInvalidURLScheme is returned when the URL scheme is not http or https.
    ErrInvalidURLScheme = errors.New("URL scheme is invalid")

    // ErrInvalidHost is returned when the host is an IP address instead of a domain name.
    ErrInvalidHost = errors.New("URL host is invalid")

    // ErrEmpty is returned when the source URL is an empty string.
    ErrEmpty = errors.New("can't be empty")

    // urlRegex is a precompiled regular expression to quickly match http/https URLs.
    urlRegex = regexp.MustCompile(`^https?://`)
)
```

<a name="bufferPool"></a>bufferPool is a sync.Pool for efficiently reusing bytes.Buffer instances.

```go
var bufferPool = sync.Pool{
    New: func() interface{} {
        return &bytes.Buffer{}
    },
}
```

<a name="GenStr"></a>
## func [GenStr](<https://github.com/redds-be/reddlinks/blob/main/internal/utils/utils.go#L493>)

```go
func GenStr(length int, charset string) (string, error)
```

GenStr generates a random string of specified length using the given charset.

Parameters:

- length: Desired length of the output string
- charset: Set of characters to choose from when generating the string

Returns:

- A randomly generated string of the specified length
- An error if random generation fails

<a name="GetLocales"></a>
## func [GetLocales](<https://github.com/redds-be/reddlinks/blob/main/internal/utils/utils.go#L369-L372>)

```go
func GetLocales(customLocalesDir string, embeddedStatic embed.FS) (map[string]PageLocaleTl, map[string]bool, error)
```

GetLocales parses locale JSON files concurrently from either a custom directory or embedded static files.

This is the main entry point for loading localization resources. It provides flexibility in sourcing locale files by supporting: 1. Reading from a custom directory 2. Reading from embedded static files

The function reads all JSON files in the specified source, extracts language codes, and parses them into a structured format for internationalization.

Performance characteristics: \- Concurrent file processing \- Minimal memory overhead \- Fail\-fast error handling

Parameters:

- customLocalesDir: Optional path to a directory containing custom locale JSON files If empty, embedded static files will be used
- embeddedStatic: An embed.FS containing embedded static locale files

Returns:

- Map of locale codes to their parsed PageLocaleTl structs
- Map of supported locale codes
- Any error encountered during processing

Example:

```
locales, supportedLocales, err := GetLocales("/path/to/locales", embeddedFS)
if err != nil {
    log.Fatal("Failed to load locales:", err)
}
```

<a name="IsURL"></a>
## func [IsURL](<https://github.com/redds-be/reddlinks/blob/main/internal/utils/utils.go#L531>)

```go
func IsURL(supposedURL string) error
```

IsURL validates whether the provided string is a well\-formed HTTP or HTTPS URL.

The function performs multiple checks:

- Ensures the URL is not empty
- Validates the URL scheme \(must be http or https\)
- Checks that the host part is valid

Parameters:

- supposedURL: The URL string to validate

Returns:

- nil if the URL is valid
- An error describing the specific validation failure

<a name="TextToB64QR"></a>
## func [TextToB64QR](<https://github.com/redds-be/reddlinks/blob/main/internal/utils/utils.go#L583>)

```go
func TextToB64QR(content string) (string, error)
```

TextToB64QR converts a string content into a base64 encoded QR code image.

The function performs the following steps: 1. Retrieves a reusable buffer from the sync.Pool 2. Creates a QR code with byte encoding and quartic error correction 3. Generates a PNG image of the QR code 4. Encodes the image to base64

Parameters:

- content: The text to be encoded into the QR code

Returns:

- A base64 encoded string representation of the QR code image
- An error if QR code generation or encoding fails

<a name="processLocaleFiles"></a>
## func [processLocaleFiles](<https://github.com/redds-be/reddlinks/blob/main/internal/utils/utils.go#L285-L289>)

```go
func processLocaleFiles(localeFileList []os.DirEntry, customLocalesDir string, embeddedStatic embed.FS) (map[string]PageLocaleTl, map[string]bool, error)
```

processLocaleFiles concurrently reads and processes multiple locale files.

This function manages the parallel processing of locale files using goroutines. It provides an efficient way to read and parse multiple locale files simultaneously.

Key features: \- Uses goroutines for concurrent file processing \- Pre\-allocates maps to reduce memory reallocations \- Stops processing if any file fails to read or parse

Parameters:

- localeFiles: List of directory entries representing locale files
- customLocalesDir: Path to the custom locales directory \(if used\)
- embeddedStatic: Embedded filesystem containing static locale files

Returns:

- Map of parsed locales \(language code to locale data\)
- Map of supported locale codes
- Any error encountered during processing

<a name="Configuration"></a>
## type [Configuration](<https://github.com/redds-be/reddlinks/blob/main/internal/utils/utils.go#L71-L86>)

Configuration defines what is going to be sent to the handlers.

DB is a pointer to the database connection, InstanceName refers to the name of the reddlinks instance, InstanceURL refers to the public URL of the reddlinks instance, Version refers to the actual version of the reddlinks instance, AddrAndPort refers to the listening port and address of the reddlinks instance, DefaultShortLength refers to the default length of generated strings for a short URL, DefaultMaxShortLength refers to the maximum length of generated strings for a short URL, DefaultMaxCustomLength refers to the maximum length of custom strings for a short URL, DefaultExpiryTime refers to the default expiry time of links records, ContactEmail refers to an optional admin's contact email, Static contains the embedded static filesystem.

```go
type Configuration struct {
    DB                     *sql.DB
    InstanceName           string
    InstanceURL            string
    Version                string
    AddrAndPort            string
    DefaultShortLength     int
    DefaultMaxShortLength  int
    DefaultMaxCustomLength int
    DefaultExpiryTime      int
    ContactEmail           string
    Static                 embed.FS
    LocalesDir             string
    Locales                map[string]PageLocaleTl
    SupportedLocales       map[string]bool
}
```

<a name="Configuration.CollectGarbage"></a>
### func \(Configuration\) [CollectGarbage](<https://github.com/redds-be/reddlinks/blob/main/internal/utils/utils.go#L434>)

```go
func (conf Configuration) CollectGarbage() error
```

CollectGarbage deletes old expired entries in the database.

This method performs database cleanup by removing links that have expired. It uses the database.RemoveExpiredLinks function to delete these outdated entries.

The method operates on the Configuration receiver and attempts to remove expired links from the associated database.

Returns:

- An error if the link removal process fails, otherwise nil.

Note: The necessity of this method may be subject to review in future iterations.

<a name="PageLocaleTl"></a>
## type [PageLocaleTl](<https://github.com/redds-be/reddlinks/blob/main/internal/utils/utils.go#L113-L205>)

PageLocaleTl defines the translatable text content for web pages.

This struct contains all text elements that appear in the UI, allowing for internationalization. Each field represents a specific piece of text on the page, and the values are loaded from language\-specific JSON files.

Field names correspond to translation keys, and their string values hold the translated content for a specific locale.

```go
type PageLocaleTl struct {
    Title                    string `json:"title"`
    AltGitHubLogo            string `json:"alt_GitHub_logo"`
    Source                   string `json:"source"`
    Version                  string `json:"version"`
    DevelopedBy              string `json:"developed_by"`
    LicensedUnder            string `json:"licensed_under"`
    GetThe                   string `json:"get_the"`
    SourceCode               string `json:"source_code"`
    Error                    string `json:"error"`
    GoBack                   string `json:"go_back"`
    PasswordRequired         string `json:"password_required"`
    AccessLink               string `json:"access_link"`
    DestinationURL           string `json:"destination_url"`
    ShortPath                string `json:"short_path"`
    CreationDate             string `json:"creation_date"`
    ExpirationDate           string `json:"expiration_date"`
    Proceed                  string `json:"proceed"`
    EnterURL                 string `json:"enter_url"`
    CustomPathTitle          string `json:"custom_path_title"`
    CustomPath               string `json:"custom_path"`
    Optional                 string `json:"optional"`
    Example                  string `json:"example"`
    IfNoneGivenPath          string `json:"if_none_given_path"`
    Reserved                 string `json:"reserved"`
    LengthTitle              string `json:"length_title"`
    Length                   string `json:"length"`
    DefaultsToLength         string `json:"defaults_to_length"`
    ExpiryDateTitle          string `json:"expiry_date_title"`
    ExpiryDate               string `json:"expiry_date"`
    DateOfExpiry             string `json:"date_of_expiry"`
    DefaultsToExpiry         string `json:"defaults_to_expiry"`
    PasswordTitle            string `json:"password_title"`
    Password                 string `json:"password"`
    Path                     string `json:"path"`
    WillAskPass              string `json:"will_ask_pass"`
    ShortenURL               string `json:"shorten_url"`
    ShortenedLink            string `json:"shortened_link"`
    LinksTo                  string `json:"links_to"`
    AccessiblePass           string `json:"accessible_pass"`
    RevealPass               string `json:"reveal_pass"`
    WillExpireOn             string `json:"will_expire_on"`
    QRAlt                    string `json:"qr_alt"`
    CopyLink                 string `json:"copy_link"`
    ShortenAnotherURL        string `json:"shorten_another_url"`
    CopiedLink               string `json:"copied_link"`
    PasswordRevealed         string `json:"password_revealed"`
    PrivacyPolicy            string `json:"privacy_policy"`
    PrivIntro                string `json:"priv_intro"`
    PrivDirect               string `json:"priv_direct"`
    PrivDirectStored         string `json:"priv_direct_stored"`
    PrivURL                  string `json:"priv_url"`
    PrivPath                 string `json:"priv_path"`
    PrivLength               string `json:"priv_length"`
    PrivExpiration           string `json:"priv_expiration"`
    PrivCreation             string `json:"priv_creation"`
    PrivPassword             string `json:"priv_password"`
    PrivPassive              string `json:"priv_passive"`
    PrivNotLog               string `json:"priv_not_log"`
    PrivUnenforceableNote    string `json:"priv_unenforceable_note"`
    PrivRemoval              string `json:"priv_removal"`
    PrivToRemove             string `json:"priv_to_remove"`
    PrivUnenforceableRemoval string `json:"priv_unenforceable_removal"`
    PrivContact              string `json:"priv_contact"`
    PrivEmail                string `json:"priv_email"`
    PrivIfEmail              string `json:"priv_if_email"`
    PrivObfuscated           string `json:"priv_obfuscated"`
    PrivWarranty             string `json:"priv_warranty"`
    PrivIssues               string `json:"priv_issues"`
    ErrNotFound              string `json:"err_not_found"`
    ErrPassAccess            string `json:"err_pass_access"`
    ErrWrongPass             string `json:"err_wrong_pass"`
    ErrCompHash              string `json:"err_comp_hash"`
    ErrGetInfo               string `json:"err_get_info"`
    ErrInvalidJSON           string `json:"err_invalid_json"`
    ErrUnableCheckURL        string `json:"err_unable_check_url"`
    ErrInvalidURL            string `json:"err_invalid_url"`
    ErrUnableTellEOW         string `json:"err_unable_tell_eow"`
    ErrParseTime             string `json:"err_parse_time"`
    ErrParseExpiry           string `json:"err_parse_expiry"`
    ErrCheckValidPath        string `json:"err_check_valid_path"`
    ErrAlphaNumeric          string `json:"err_alpha_numeric"`
    ErrRedirectionLoop       string `json:"err_redirection_loop"`
    ErrHashPass              string `json:"err_hash_pass"`
    ErrPathInUse             string `json:"err_path_in_use"`
    ErrNoSpaceLeft           string `json:"err_no_space_left"`
    ErrUnableLoadPage        string `json:"err_unable_load_page"`
    ErrUnableReadForm        string `json:"err_unable_read_form"`
    ErrUnableReadLength      string `json:"err_unable_read_length"`
    ErrReadPass              string `json:"err_read_pass"`
    ErrUnableGen             string `json:"err_unable_gen"`
    InfoLengthChange         string `json:"info_length_change"`
}
```

<a name="GetLocale"></a>
### func [GetLocale](<https://github.com/redds-be/reddlinks/blob/main/internal/utils/utils.go#L405>)

```go
func GetLocale(req *http.Request, locales map[string]PageLocaleTl, supportedLocales map[string]bool) PageLocaleTl
```

GetLocale determines the appropriate PageLocaleTl struct based on the client's language preference. It extracts the language from the "Accept\-Language" HTTP header, checks if it's supported, and returns the corresponding locale from the configuration. If the language is not specified or not supported, it defaults to English \("en"\).

Parameters:

- req: The HTTP request containing the "Accept\-Language" header
- locales: A map of PageLocaleTl struct containing all the locales
- supportedLocales: A map indicating which locale is supported

Returns:

- PageLocaleTl: The localization struct for the determined language

<a name="Parameters"></a>
## type [Parameters](<https://github.com/redds-be/reddlinks/blob/main/internal/utils/utils.go#L96-L103>)

Parameters defines the structure of the JSON payload that will be read from the user.

URL is the URL to shorten, Length is the length of the string that will be generated, Path refers to the custom string used in the shortened URL, ExpireAfter refers the time from now after which the link will expire, ExpireDate refers to the exact expiration date for the link, Password refers to a password to protect a link from being accessed by anybody.

```go
type Parameters struct {
    URL         string `json:"url"`
    Length      int    `json:"length"`
    Path        string `json:"customPath"`
    ExpireAfter string `json:"expireAfter"`
    ExpireDate  string `json:"expireDate"`
    Password    string `json:"password"`
}
```

<a name="DecodeJSON"></a>
### func [DecodeJSON](<https://github.com/redds-be/reddlinks/blob/main/internal/utils/utils.go#L457>)

```go
func DecodeJSON(req *http.Request) (Parameters, error)
```

DecodeJSON decodes the JSON payload from an HTTP request into a Parameters struct.

It handles various error scenarios, including:

- Empty request bodies
- Invalid JSON formatting
- Oversized request payloads \(more than 1MB\)

Parameters:

- req: A pointer to the http.Request containing the JSON payload

Returns:

- A Parameters struct populated with decoded JSON data
- An error if decoding fails, with detailed error information

<a name="emptyCloser"></a>
## type [emptyCloser](<https://github.com/redds-be/reddlinks/blob/main/internal/utils/utils.go#L625-L627>)

It satisfies the io.WriteCloser interface required by some image encoding methods.

```go
type emptyCloser struct {
    io.Writer
}
```

<a name="emptyCloser.Close"></a>
### func \(emptyCloser\) [Close](<https://github.com/redds-be/reddlinks/blob/main/internal/utils/utils.go#L630>)

```go
func (emptyCloser) Close() error
```

Close allows the buffer to be used with writers that expect a Closer.

<a name="localeResult"></a>
## type [localeResult](<https://github.com/redds-be/reddlinks/blob/main/internal/utils/utils.go#L209-L213>)

localeResult represents the parsed outcome of reading and processing a single locale file. It encapsulates the language code, the parsed locale data, and any potential error.

```go
type localeResult struct {
    lang   string
    locale PageLocaleTl
    err    error
}
```

<a name="readLocaleFile"></a>
### func [readLocaleFile](<https://github.com/redds-be/reddlinks/blob/main/internal/utils/utils.go#L232-L236>)

```go
func readLocaleFile(localeFile os.DirEntry, customLocalesDir string, embeddedStatic embed.FS) localeResult
```

readLocaleFile reads and parses a single locale file from either a custom directory or embedded static files.

This function handles the file reading and JSON parsing for a specific locale file. It supports two reading strategies: 1. Reading from a custom directory 2. Reading from embedded static files

Parameters:

- file: The directory entry representing the locale file to be read
- customLocalesDir: Path to the custom locales directory \(if used\)
- embeddedStatic: Embedded filesystem containing static locale files

Returns:

- A localeResult struct containing:
- The language code extracted from the filename
- The parsed locale data
- Any error encountered during reading or parsing

Generated by [gomarkdoc](<https://github.com/princjef/gomarkdoc>)