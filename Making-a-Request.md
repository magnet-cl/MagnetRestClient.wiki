## Making a Request

```
VolleyManager manager = VolleyManager.getInstance(getApplicationContext());
String url ="http://www.google.com";

// Request a string response from the provided URL.
StringRequest stringRequest = new StringRequest(Request.Method.GET, url,
            new Response.Listener() {
    @Override
    public void onResponse(String response) {
        // response
    }
}, new Response.ErrorListener() {
    @Override
    public void onErrorResponse(VolleyError error) {
        Toast.makeText(getApplicationContext(), "That didn't work!", 
            Toast.LENGTH_LONG).show();
    }
});

manager.getRequestQueue().add(stringRequest);
```


The library encapsulates Volley <i>RequestQueue</i> and other functionality in the <i>VolleyManager</i> class. VolleyManager is a singleton class, and ```VolleyManager.getInstance(context)``` returns the singleton instance. A key concept is that context must be the Application context, not an Activity context. This  ensures that the RequestQueue will last for the lifetime of your app, instead of being recreated every time the activity is recreated (for example, when the user rotates the device). 
