# Frontend technical specification

- Create a static website that serves an html resume. 

'##  Resume Format Considerations 
I have the right to work in the UK and US, and I followed the [resume](https://www.careers.ox.ac.uk/files/traditional-cv-examplepdf) (CV) structured provided by the [Oxford University Careers Service](https://www.careers.ox.ac.uk/)

I used Gemini to generate the HTML and CSS for the resume, and made edits after. 

Promot to Gemini: 
```text
Convert this resume format into html 
Do not use a CSS framework 
Use the least amount of CSS tags
```

PDF provided to LLM: 
![](./docs/traditional-cv-example.pdf)

This was the [generated output](link to generated output)

# HTML edits 
- The viewport meta tag is width=device-width is included so that mobile styling scales normally
- CSS will be in a separate style sheet