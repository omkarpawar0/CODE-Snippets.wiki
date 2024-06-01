@import url('https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap');


* {
    text-decoration: none;
    list-style: none;
    box-sizing: border-box;
    padding: 0%;
    margin: 0%;
    font-family: "Poppins", sans-serif;
}


html {
    scroll-behavior: smooth;
}

:root {
    --color-yellow-btn: #FFEF61;
    --color-orange: #ff792d;
    --color-gray: #888888;


}

.web-container a{
    color: black;
    text-decoration: none;
}

button.btn-style {
    background: var(--color-yellow-btn);
    padding: 10px 20px;
    border-radius: 5px;
    color: black;
}

/* NAV bar */
.web-container .scroll1 {
    background: white;
}

.web-container .scroll1 img {
    width: 160px;
    animation: anm-1 1.5s linear;
}

@keyframes anm-1 {
    40% {
        transform: perspective(200px) rotateX(40deg);
    }
}

.web-container .navbar {
    align-items: baseline;
}

.web-container .scroll1 #navbarText {
    gap: 50px;
    align-items: baseline;
    margin-top: 25px;
}

.web-container .scroll1 a.active {
    color: var(--color-orange) !important;
    font-weight: 600;
}

.web-container .scroll1 #navbarText a {
    font-size: 19px;
    margin-inline: 20px;
    font-weight: 500;
    color: rgb(0, 0, 0);
}

.web-container .after-scroll-nav #navbarText a {
    color: gray;
    font-size: 16px;
}

.web-container .on-click-bg-color {
    background: rgba(255, 255, 255, 0.313);
    backdrop-filter: blur(2px);
    color: black;
}

.web-container .on-click-bg-color a {
    color: black !important;
}

.web-container .scroll1 #logo-2 {
    display: none;
}

.web-container .after-scroll-nav {
    background: rgb(255, 252, 252);
    color: black;
    position: fixed;
    top: 0px;
    left: 0px;
    box-shadow: 0px 10px 5px rgba(100, 93, 12, 0.055);
    animation: nav-anim 0.3s linear;
}

@keyframes nav-anim {
    0% {
        top: -50px;
        scale: 0.8;
    }

    100% {
        top: 0;
    }
}

.web-container .after-scroll-nav #navbarText a {
    font-weight: 500;
}

.web-container .after-scroll-nav .active-nav-btn {
    color: rgb(2, 2, 2) !important;
    font-weight: 600;
}

.web-container .after-scroll-nav #logo {
    display: none;
}

.web-container .after-scroll-nav #logo-2 {
    display: inline-block;
}

.web-container nav .nav-btns button span {
    display: inline-block;
    transition: all 0.3s linear;
}

.web-container nav .nav-btns button:hover span {
    translate: 0px -40px;
}

/* ========================BANNER */
.web-container .banner {
    padding-top: 180px;
    padding-left: 100px;
    min-height: 100vh;
    width: 100%;
    background: lightblue;
    /* overflow: hidden; */
}

.web-container .banner .banner-left {
    margin-bottom: 70px;
}

.web-container .banner .banner-left p {
    padding-left: 10px;
    font-size: 18px;
}


.web-container .banner .banner-left p i {

    animation: banner-index-anim 3s linear infinite;
}

@keyframes banner-index-anim {
    50% {
        translate: -8px;
    }
}

.web-container .banner .banner-left h1 {
    font-size: 50px;
    font-weight: 600;
    margin-bottom: 20px;
}

.web-container .banner .banner-left h1 span {
    animation: plus-anim 7s linear infinite;
    display: inline-block;
}

@keyframes plus-anim {
    20% {
        color: red;
        text-shadow: 0px 0px 10px rgba(125, 89, 17, 0.164);
    }

    80% {
        color: red;
        text-shadow: 0px 0px 10px rgba(125, 89, 17, 0.205);
    }
}

.web-container .banner .banner-right img {
    width: 100%;
}

 

/* **************************Footer / */
.web-container footer {
    background-size: 100% 100%;
    background: white;
    width:100%;
}

.web-container footer button {
    padding: 10px 20px;
    border-radius: 20px;
    font-size: 15px;
}

.web-container .footer {
    min-height: 21rem;
    background-size: 100% 100%;
    padding: 3rem 0 0rem 0;
    padding-inline: 150px;
    background-size: 100% 100%;
    color: rgb(0, 0, 0);
    background-image: url('/assets/images/footer/bg-footer.png');
    position: relative;
    z-index: 2;/ border-radius: 150px 0px 0px 0px;
}

.web-container .footer .content {
    margin-top: 3rem;
}

.web-container .footer .footer-first {
    translate: 0px -30px;
}

.web-container .footer .footer-first .btm {
    margin-top: 20px;
}

.web-container .footer .footer-first span {
    font-size: 20px;
    display: inline-block;
    margin-inline: 5px;
}

.web-container .footer p {
    font-size: 15px;
}

.web-container .footer img.logo {
    width: 100%;
    max-width: 15rem;
    margin-bottom: 5px;
}

.web-container .footer h3 {
    font-size: 1.3rem;
    margin-bottom: 15px;
    font-weight: 600;
    color: var(--color-orange);
}

.web-container .footer ul li {
    margin-bottom: 5px;
}

.web-container .footer a {
    color: var(--color-medium-gray);
    text-decoration: none;
    font-size: 1rem;
    font-weight: normal;
}

.web-container .footer p {
    color: var(--color-medium-gray);
}

.web-container .footer a i {
    color: rgb(0, 0, 0);
    font-size: 1.8rem;
    margin-right: 0.5rem;
}

.web-container .footer .copyright {
    font-size: 1.3rem;
    color: white;
}

.web-container .footer .mail-body {
    border: 1px solid rgb(104, 104, 104);
    padding: 10px 15px;
    width: fit-content;
    border-radius: 5px;
}

.web-container .footer .mail-body button {
    border: none;
    background: transparent;
    padding: 0px;
    margin: 0px;
    font-size: 14px;
    font-weight: normal;
}

.web-container .footer .mail-body input {
    border: none;
    background: transparent;
    columns: white;
}

.web-container .footer .mail-body input:focus {
    outline: none;
    color: white;
}

.web-container footer .footer-btm {
    padding-block: 30px;
    color: white;
}

.web-container .footer .footer-btm span {
    color: white;
    text-decoration: underline;
}


 