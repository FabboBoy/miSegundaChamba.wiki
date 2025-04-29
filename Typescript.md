# This the workflow for the typescrip new proyect...

mermaid.initialize({
  startOnLoad: true
});

const graphDefinition = `
  graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
`;

mermaid.mermaidAPI.render('mermaid-diagram', graphDefinition);