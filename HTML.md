<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>core-9</title>

    <!-- STYLE STARTS -->

    <!-- bootstrap link  -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet"
        integrity="sha384-QWTKZyjpPEjISv5WaRU9OFeRpok6YctnYmDr5pNlyT2bRjXh0JMhjY6hW+ALEwIH" crossorigin="anonymous">
    <div class=""></div>


    <!-- Font awsome cdn -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css"
        integrity="sha512-SnH5WK+bZxgPHs44uWIX+LLJAJ9/2PkPKZ5QiAj6Ta86w+fsb2TkcmfRyVX3pBnMFcV7oQPJkl9QevSCWr3W6A=="
        crossorigin="anonymous" referrerpolicy="no-referrer" />

    <!-- Main styel -->
    <link rel="stylesheet" href="assets/css/style.css">

    <!-- locomotive js -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/locomotive-scroll@4.1.4/dist/locomotive-scroll.min.css">


    <!-- SWiper js -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.css" />


    <!-- AOS Anim -->
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
</head>

<body>

    <div class="web-container" id="main-container">
        <!-- ------------Navbar starts here ------------ -->
        <div class="scroll1 fixed-top" id="add-scroll-anim">
            <nav class="navbar navbar-dark navbar-expand-lg container">
                <div class="d-flex container-fluid px-3" style="width: 100%" id="ps">
                    <div>
                        <a href="index.html"><img src="assets/images/logo/logo.jpg" alt="" id="logo" /></a>
                        <a href="index.html"><img src="assets/images/logo/logo.jpg" alt="" id="logo-2" /></a>
                    </div>

                    <button onclick="navbg()" class="navbar-toggler text-light" type="button" data-bs-toggle="collapse"
                        data-bs-target="#navbarText" aria-controls="navbarText" aria-expanded="false"
                        aria-label="Toggle navigation"> <span class="navbar-toggler-icon"></span>
                    </button>

                </div>

                <div class="collapse navbar-collapse w-50" id="navbarText">
                    <div class="navbar-nav nav-clickables mx-auto">
                        <a class="nav-link active" href="#faq">FAQ</a>
                        <a class="nav-link" href="#Pricing">Pricing</a>
                        <a class="nav-link" href="#Schedule-A-Call">Schedule A Call</a>
                    </div>
                </div>
            </nav>
        </div>
        <!-- ==============nav Ends here============ -->

        <!-- BANNER STARTS HERE -->
        <div class="banner">
            <div class="container-fluid">
                <div class="row">
                    <div class="col-xl-6 col-12 banner-left">
                         

                    <div class="col-xl-6  d-none d-xl-block banner-right">
                        <img src="" alt="">
                    </div>
                </div>
            </div>
        </div>
        <!-- Banner ends here -->
 
 

        <!-- ------------------------------FOOTER -->
        <footer role="contentinfo">
            <div class="footer">
                <div class="container middle-content content">
                    <div class="row">
                        <div class="col-lg-3 mb-4 mb-md-0 footer-first"> <img src="assets/images/logo/logo.jpg"
                                class="logo" alt="" />

                            <ul class="d-flex gap-3 mt-4 ms-1">
                                <li> <a href="#"><i class="fa-brands fa-linkedin"></i></a> </li>
                                <li> <a href="#"><i class="fa-brands fa-facebook"></i></a> </li>
                                <li> <a href="#"><i class="fa-brands fa-whatsapp"></i></a> </li>
                                <li> <a href="#"><i class="fa-brands fa-twitter"></i></a> </li>
                            </ul>
                        </div>
                        <div class="col-lg-9 ms-auto">
                            <div class="row site-section pt-0">
                                <div class="col-md-3 mb-4 mb-md-0 needhelp">
                                    <h3>Overview</h3>
                                    <ul class="list-unstyled">
                                        <li><a href="#">Typical Pricing </a></li>
                                        <li> <a href="#">Typical Tasks </a> </li>
                                        <li><a href="#"> Talent Guarantee</a></li>
                                    </ul>
                                </div>
                                <div class="col-md-3 mb-4 mb-md-0">
                                    <h3>Useful Links</h3>
                                    <ul class="list-unstyled">
                                        <li><a href="#home">Home </a></li>
                                        <li><a href="#aboutus">About Us</a></li>
                                        <li><a href="#service">Services</a></li>
                                    </ul>
                                </div>
                                <div class="col-md-3 mb-4 mb-md-0">
                                    <h3>Our Policy</h3>
                                    <ul class="list-unstyled">
                                        <li> <a href="termsAndCondition.html"> Terms and Conditions</a> </li>
                                        <li> <a href="privacyPolicy.html"> Privacy policy</a> </li>
                                        <li> <a href="refundpolicy.html"> Refund Policy</a> </li>
                                    </ul>
                                </div>
                                <div class="col-md-3 mb-4 mb-md-0 fourth-col">
                                    <h3>Need to reach us?</h3>
                                    <p>We’re here to answer all your questions. Fill out our contact form and we’ll
                                        connect you with the people who can help.</p>

                                    <button>Contact us</button>
                                </div>
                            </div>
                        </div>
                        <div class="footer-btm">
                            <div>

                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </footer>


    </div>
    <!-- Web-container ends here -->
    <!-- =========   javscript starts here ================   -->

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"
        integrity="sha384-YvpcrYf0tY3lHB60NNkmXc5s9fDVZLESaAA55NDzOxhy9GkcIdslK1eN7N6jIeHz"
        crossorigin="anonymous"></script>
    </div>

    <!-- locomotive js -->
    <script src="https://cdn.jsdelivr.net/npm/locomotive-scroll@4.1.4/dist/locomotive-scroll.min.js"></script>

    <!-- main -->
    <script src="assets/js/script.js"></script>

    <!-- Swiper JS -->
    <script src="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.js"></script>


    <!-- AOS Animation -->
    <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>

    <script>
        AOS.init();
    </script>
</body>

</html>