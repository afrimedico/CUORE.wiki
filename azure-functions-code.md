```
#r "Newtonsoft.Json"

using System.Net;
using Microsoft.Azure.WebJobs.Host;
using Newtonsoft.Json.Linq;

public static async Task<HttpResponseMessage> Run(HttpRequestMessage req, IAsyncCollector<dynamic> outputDocument, TraceWriter log)
{
    log.Info("Function invoked.");
    dynamic data = await req.Content.ReadAsAsync<object>();
    dynamic item = JObject.Parse(data.ToString());

    string text = item.SmsInfo;
    string[] list = text.Split(new char[] {','});
    string code = "";
    foreach (var s in list) {
        if (s.Length > 0) {
                switch (s[0]) {
                    case '@':
                        item.userName = s.Substring(1);
                        break;
                    case 'N':
                        item.customerName = s.Substring(1);
                        break;
                    case 'T':
                        item.ringupDate = s.Substring(1);
                        break;
                    case 'M':
                        item.collection = s.Substring(1);
                        break;
                    case 'D':
                        item.remaining = s.Substring(1);
                        break;
                    case 'K':
                        code = s.Substring(1);
                        break;
                    case 'U':
                        item.Add(code+"_use", s.Substring(1));
                        break;
                    case 'A':
                        item.Add(code+"_add", s.Substring(1));
                        break;
                }
        }        
        }

    outputDocument.AddAsync(item);
    return req.CreateResponse(HttpStatusCode.OK);
}
```
