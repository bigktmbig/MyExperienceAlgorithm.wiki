* hidden up/down arrows
input[type='number'] {
    -moz-appearance:textfield;
}

input::-webkit-outer-spin-button,
input::-webkit-inner-spin-button {
    -webkit-appearance: none;
}

<input id="test" type="number">

=================================================================2019/01/21 Responsive Ipad pro 12.9 inches
@media only screen and (max-width: 900px), 
(height: 1024px) and (width: 1366px) and (-webkit-min-device-pixel-ratio: 1.5) and (orientation: landscape), 
(width: 1024px) and (height: 1366px) and (-webkit-min-device-pixel-ratio: 1.5) and (orientation: portrait)  {}

=====================================================20191015 footer alway bottom webpage
HTML:
<header>HEADER</header>
<article>
  <input type='checkbox' id='c' />
  <label for='c'>Toggle Content Height</label>
</article>
<footer>FOOTER</footer>

CSS:
html{ 
    height: 100%; 
}
body{ 
    min-height: 100%;
    position: relative;
    padding-top: 100px;
}
body::after{ 
    content: ''; 
    display: block; 
    height: 100px; 
}

.footer {
  position: absolute;
  left: 20px;
  right: 20px;
  bottom: 30px;
}