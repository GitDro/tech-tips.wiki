### [Rendering animated plots in vscode](https://plotly.com/python/animations/)

If using plotly.express, the default renderer can be changed:

```import plotly.io as pio
pio.renderers.default = 'notebook_connected'
```

This will change the renderer to a version that uses the Plotly JS code directly and in online mode.

If using `plotly.graph_objects` you can change the default renderer as above or call out the renderer explicitly during `fig.show()` calls:

`fig.show(renderer='notebook_connected')`

[Source](https://github.com/microsoft/vscode-jupyter/issues/4364#issuecomment-817352686)

---

Using `fig.show("notebook")` and `fig.show("notebook_connected")` do result in [animations](https://plotly.com/python/animations/) working for me.

**Note:** `fig.show("notebook")` also needed for plot to show up in exported HTML files.

[Source](https://github.com/microsoft/vscode-jupyter/issues/4364#issuecomment-830132169)

---

### [Writing images](https://plotly.com/python/static-image-export/)

`fig.write_image("images/fig1.png")`
