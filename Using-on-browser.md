
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <!-- Import Graphviz -->
    <script src="https://unpkg.com/ts-graphviz/lib/bundle.min.js"></script>
    <!--
        Note: If you want to specify a version, follow the notation below.
        <script src="https://unpkg.com/ts-graphviz@0.4.1/lib/bundle.min.js"></script>

        Note: If you want to use the pre-compressed bundle, remove `.min`.
        <script src="https://unpkg.com/ts-graphviz/lib/bundle.js"></script>
    -->
    <title>Graphviz Sample</title>
</head>
<body>
    <pre id="dot"></pre>    
    <script>
        const G = graphviz.digraph('G', g => {
            g.subgraph('A', A => {
                const node1 = A.node('A_node1');
                const node2 = A.node('A_node2');
                A.edge([node1, node2]);
            });
            g.subgraph('B', B => {
                const node1 = B.node('B_node1');
                const node2 = B.node('B_node2');
                B.edge([node1, node2]);
            });
            g.edge(['node1', 'node2']);
        });
        const dot = G.toDot();

        const target = document.getElementById('dot');
        target.innerText = dot;
    </script>
</body>
</html>
```
