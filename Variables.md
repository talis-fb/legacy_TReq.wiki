# Tera
It's possible to use a template-language in Url and Body of requests.

TReq uses [Tera](https://tera.netlify.app/). It's a template engine for Rust inspired by Jinja2 and Django templates. 

Most of basic features you'd use with Jinja2 you can use with here with Tera.

# Creating variables

You can press <kbd>g</kbd> <kbd>v</kbd> command to open a pop up to check and modify variables.

key | command
--- | ---
<kbd>n</kbd> | create a new variable, opening a pop-up to edit title
<kbd>e</kbd> | EDIT current variable
<kbd>d</kbd> | REMOVE current variable

# Examples

```jinja2
{
    {# This is a comment in body #}
    "name": "{{ name_dev }}",
    "age": "{{ age }}"
}
```

```jinja2
    {# URL #}
    POST
    https://host.com/{{ route }}/mac

    {# Body #}
{
    {% set products = [mac1, mac2] %}

    "products": [
        {% for product in products %}
        {
            "mac": "{{ product | lower | replace(from=":", to="") }}",
            "index": "{{ loop.index }}"
        }
        {% endfor %}
    ]
}
```

# Global VS Session variables

* **Global**: Persistents. They're stored in disk in any change. 
* **Session**: Only available during the current session, when TReq is closed they're lost.

# Template Guide
https://tera.netlify.app/docs/#templates
