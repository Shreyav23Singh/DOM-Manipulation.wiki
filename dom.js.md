    //console.dir(document)

    //console.log(document.location)   //we can use any of tyhe property of domain

    //console.log(document.URL)       //we can also access URL

    //console.log(document.title)  //we can also see title
    // document.title=123; We camn change the title of the web page also

    //console.log(document.doctype);   //
    //console.log(document.head);
    //console.log(document.body);
    //console.log(document.all); /*This is the output got -whole html tag used in this web page ==>
   // dom.js:13 HTMLAllCollection(25)   [html, head, meta, meta, meta, link, title, body, header#main-header.bg-success.text-white.p-4.mb-3, div.container,
    //    h1#header-title, span, div.container, div#main.card.card-body, h2.title, form.form-inline.mb-3, input.form-control.mr-2, input.btn.btn-dark, h2.title, 
    //    ul#items.list-group, li.list-group-item, li.list-group-item, li.list-group-item, li.list-group-item, script, viewport: meta, main-header: 
    //    header#main-header.bg-success.text-white.p-4.mb-3, header-title: h1#header-title, main: div#main.card.card-body, items: ul#items.list-group] */

        //we can acess the element index wise also
   // console.log(document.all[10])

    //we can also change content 
    //console.log(document.all[10].textContent='Hello my Success , I am working hard for you and very soon I will grap you')

   // console.log(document.forms) // This will represent the forms element (as in these only one form is there which is on [0] index)
    //console.log(document.links)
    //console.log(document.implementation) //	Returns the DOM implementation
    //console.log(document.inputEncoding) //Returns the document's encoding (character set)
    //console.log(document.strictErrorChecking) //	Returns if error checking is enforced
    //console.log(document.scripts) //Returns all <script> elements
   // console.log(document.readyState) //Returns the (loading) status of the document

//Finding HTML elements - document.getElementById - we can get element by element by Id
console.log(document.getElementById('header-title'))
var headerTitle =document.getElementById('header-title')
console.log(headerTitle)
headerTitle.textContent='Hello';
headerTitle.innertext='Hii Buddy';
headerTitle.innerHTML='<h1>Hello</h3>';
headerTitle.style.borderBottom='solid 3px black'
headerTitle.style.backgroundColor='red';