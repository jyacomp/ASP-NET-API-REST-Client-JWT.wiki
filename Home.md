## Crear un app Vacía > MVC

## Se instalan los paquetes NuGet (y se actualiza los demas)
```console
  > Microsoft.AspNet.WebApi.Client
```
## Web.config
### Se agrega la configuración para el token
```xml
<configuration>
  <appSettings>
    <add key="Uri" value="http://localhost:50000/api/"/>
    <add key="Token" value="[token]"/>
  </appSettings>
</configuration>
```	
## GetHttpClient.cs
### Se agrega la clase que implementará la comunicacion con el servicio mediante autenticacion basada en token
```csharp
using System;
using System.Collections.Generic;
using Newtonsoft.Json;
using System.Net.Http;
using System.Text;

namespace WebApp.Controllers
{
    public static class GetHttpClient
    {
        // PUT Request
        public static IList<T> GetRequest<T>(HttpClient httpClient, Uri uri, string requestUri)
        {
            IList<T> response = null;
            httpClient.BaseAddress = uri;
            var responseTask = httpClient.GetAsync(requestUri);
            responseTask.Wait();
            var result = responseTask.Result;
            if (result.IsSuccessStatusCode)
            {
                var readTask = result.Content.ReadAsAsync<IList<T>>();
                readTask.Wait();
                response = readTask.Result;
            }
            else
            {
                throw new HttpRequestException();
            }
            httpClient.Dispose();
            return response;
        }
        // GET Request
        public static T GetRequest<T>(HttpClient httpClient, Uri uri, string requestUri, string value)
        {
            T response = Activator.CreateInstance<T>();
            httpClient.BaseAddress = uri;
            var responseTask = httpClient.GetAsync(requestUri + "/" + value);
            responseTask.Wait();
            var result = responseTask.Result;
            if (result.IsSuccessStatusCode)
            {
                var readTask = result.Content.ReadAsAsync<T>();
                readTask.Wait();
                response = readTask.Result;
            }
            else
            {
                throw new HttpRequestException();
            }
            httpClient.Dispose();
            return response;
        }
        // POST Request
        public static T PostRequest<T>(HttpClient httpClient, Uri uri, string requestUri, object data)
        {
            T response = Activator.CreateInstance<T>();
            httpClient.BaseAddress = uri;

            var json = JsonConvert.SerializeObject(data);
            var content = new StringContent(json, UnicodeEncoding.UTF8, "application/json");

            var responseTask = httpClient.PostAsync(requestUri, content);
            responseTask.Wait();
            var result = responseTask.Result;
            result.EnsureSuccessStatusCode();
            if (result.IsSuccessStatusCode)
            {
                var readTask = result.Content.ReadAsAsync<T>();
                readTask.Wait();
                response = readTask.Result;
            }
            else
            {
                throw new HttpRequestException();
            }
            httpClient.Dispose();
            return response;
        }
        // PUT Request
        public static T PutRequest<T>(HttpClient httpClient, Uri uri, string requestUri, object data, string value)
        {
            T response = Activator.CreateInstance<T>();
            httpClient.BaseAddress = uri;

            var json = JsonConvert.SerializeObject(data);
            var content = new StringContent(json, UnicodeEncoding.UTF8, "application/json");

            var responseTask = httpClient.PutAsJsonAsync(requestUri + value, (T)data);
            responseTask.Wait();
            var result = responseTask.Result;
            result.EnsureSuccessStatusCode();
            if (result.IsSuccessStatusCode)
            {
                var readTask = result.Content.ReadAsAsync<T>();
                readTask.Wait();
                response = readTask.Result;
            }
            else
            {
                throw new HttpRequestException();
            }
            httpClient.Dispose();
            return response;
        }
    }
}
```
## HomeController.cs
### Se crear un controlador que consuma el servicio
```csharp
using System;
using System.Configuration;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Web.Mvc;

namespace WebApp.Controllers
{
    class Persona
    {
        public string id { get; set; }
        public string nombre { get; set; }
    }

    public class HomeController : Controller
    {
        Uri uri = new Uri(ConfigurationManager.AppSettings["Uri"]);
        HttpClient client = new HttpClient()
        {
            DefaultRequestHeaders = { Authorization = new AuthenticationHeaderValue("Bearer", ConfigurationManager.AppSettings["Token"]) }
        };
        // GET: Home
        public ActionResult Index()
        {
            return View();
        }
        // GET: Home/Get
        public ActionResult Get()
        {
            try
            {
                var response = GetHttpClient.GetRequest<Persona>(client, uri, "values", "1");
                return Json(response, JsonRequestBehavior.AllowGet);
            }
            catch (Exception e)
            {
                return Content(e.Message);
            }
        }
        // GET: Home/GetId
        public ActionResult GetId(string id)
        {
            try
            {
                var response = GetHttpClient.GetRequest<Persona>(client, uri, "values", id);
                return Json(response, JsonRequestBehavior.AllowGet);
            }
            catch (Exception e)
            {
                return Content(e.Message);
            }
        }
        // GET: Home/Post
        public ActionResult Post()
        {
            var persona = new Persona { id = "0", nombre = "nombre" };
            try
            {
                var response = GetHttpClient.PostRequest<Persona>(client, uri, "values", persona);
                return Json(response, JsonRequestBehavior.AllowGet);
            }
            catch (Exception e)
            {
                return Content(e.Message);
            }
        }
        // GET: Home/Put
        public ActionResult Put(string id)
        {
            var persona = new Persona { id = id, nombre = "nombre" + id };
            try
            {
                var response = GetHttpClient.PutRequest<Persona>(client, uri, "values", persona, id);
                return Json(response, JsonRequestBehavior.AllowGet);
            }
            catch (Exception e)
            {
                return Content(e.Message);
            }
        }
        // GET: Home/Delete
        public ActionResult Delete(string id)
        {
            var persona = new Persona { id = id, nombre = "nombre" + id };
            try
            {
                var response = GetHttpClient.PostRequest<Persona>(client, uri, "values", persona);
                return Json(response, JsonRequestBehavior.AllowGet);
            }
            catch (Exception e)
            {
                return Content(e.Message);
            }
        }
    }
}
```