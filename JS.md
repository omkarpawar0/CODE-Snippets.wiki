//   locomotive


let navscroll = document.getElementById("add-scroll-anim");

addEventListener("scroll", function () {
    // nav scroll BG COLOR

    if (window.scrollY > 200 && window.scrollY < 700) {
        navscroll.classList.add("d-none");
    } else {
        navscroll.classList.remove("d-none");
    }

    if (window.scrollY > 700) {
        navscroll.classList.add("after-scroll-nav");
    } else {
        navscroll.classList.remove("after-scroll-nav");
    }

    if (window.scrollY > 500) {
        this.document.getElementById("mti").classList.add("d-grid");
    } else {
        this.document.getElementById("mti").classList.remove("d-grid");
    }
});

let brr = document.getElementById("banner-right");
brr.addEventListener("mousemove", function (e) {
    brr.style.transform = `rotate3d( -${e.clientX}, -${e.clientY}, -1 ,-${e.clientY * 0.05
        }deg)`;
});

let br1 = document.getElementById("banner-right");
brr.addEventListener("mouseout", function (e) {
    brr.style.transform = `translate3d(0px,0px, 0px)`;
});

// // Active
const activeside = document.querySelectorAll(".nav-link");

// if we we click any link it will get active and the perticula function start working
activeside.forEach((item) => item.addEventListener("click", activelink));

function activelink() {
    activeside.forEach((item) => item.classList.remove("active-nav-btn"));
    this.classList.add("active-nav-btn");
}

function navbg() {
    navscroll.classList.toggle("on-click-bg-color");
}



// Swiper js
var swiper = new Swiper(".mySwiper", {
    watchSlidesProgress: true,
    slidesPerView: 3,
});

 