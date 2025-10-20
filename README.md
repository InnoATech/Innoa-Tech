<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Tienda Online</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .product-card {
            transition: transform 0.2s ease-in-out, box-shadow 0.2s ease-in-out;
        }
        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }
        #toast {
            transition: transform 0.5s ease-in-out, opacity 0.5s ease-in-out;
        }
    </style>
</head>
<body class="bg-gray-100">

    <!-- Encabezado -->
    <header class="bg-yellow-400 p-4 shadow-md">
        <div class="container mx-auto flex justify-between items-center">
            <h1 class="text-3xl font-bold text-gray-800">MiTienda</h1>
            <div class="relative w-full max-w-lg">
                <input type="text" id="search-bar" placeholder="Buscar productos..." class="w-full p-2 pl-10 rounded-md border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500">
                <i class="fas fa-search absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-400"></i>
            </div>
        </div>
    </header>

    <!-- Contenido Principal -->
    <main class="container mx-auto p-4 md:p-8">
        <div class="md:flex md:gap-8">

            <!-- Columna de Productos -->
            <div class="w-full md:w-2/3">
                <h2 class="text-2xl font-semibold mb-6 text-gray-700">Nuestros Productos</h2>
                <div id="product-list" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                    <!-- Los productos se insertarán aquí dinámicamente -->
                </div>
            </div>

            <!-- Columna del Carrito -->
            <aside class="w-full md:w-1/3 mt-8 md:mt-0">
                <div class="bg-white p-6 rounded-lg shadow-lg sticky top-8">
                    <h2 class="text-2xl font-semibold mb-4 border-b pb-4 text-gray-800">
                        <i class="fas fa-shopping-cart mr-2 text-blue-500"></i>Tu Carrito
                    </h2>
                    <div id="cart-items" class="mb-4 max-h-96 overflow-y-auto">
                        <!-- Items del carrito se insertarán aquí -->
                    </div>
                    <div class="border-t pt-4">
                        <div class="flex justify-between items-center font-bold text-xl mb-4">
                            <span>Total:</span>
                            <span id="cart-total">$0.00</span>
                        </div>
                        <button id="checkout-button" class="w-full bg-green-500 text-white py-3 rounded-lg font-semibold text-lg hover:bg-green-600 transition-colors disabled:bg-gray-400 disabled:cursor-not-allowed flex items-center justify-center gap-2">
                            <i class="fab fa-whatsapp"></i> Finalizar Compra
                        </button>
                    </div>
                </div>
            </aside>
        </div>
    </main>

    <!-- Notificación (Toast) -->
    <div id="toast" class="fixed bottom-5 right-5 bg-gray-800 text-white py-2 px-4 rounded-lg shadow-lg opacity-0 transform translate-y-10">
        <p><i class="fas fa-check-circle mr-2 text-green-400"></i>¡Producto añadido al carrito!</p>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {

            // --- CONFIGURACIÓN ---
            // ¡IMPORTANTE! Reemplaza este número con tu número de WhatsApp, incluyendo el código de país.
            const tuNumeroDeWhatsapp = '584127004690'; 
            
            // Aquí puedes agregar, quitar o modificar tus productos.
            const products = [
                { id: 1, name: 'Laptop Pro X', price: 1250.00, imageUrl: 'https://placehold.co/400x300/EBF5FF/737373?text=Laptop' },
                { id: 2, name: 'Smartphone Z1', price: 800.50, imageUrl: 'https://placehold.co/400x300/EBF5FF/737373?text=Smartphone' },
                { id: 3, name: 'Auriculares Inalámbricos', price: 150.00, imageUrl: 'https://placehold.co/400x300/EBF5FF/737373?text=Auriculares' },
                { id: 4, name: 'Smartwatch Fit', price: 250.75, imageUrl: 'https://placehold.co/400x300/EBF5FF/737373?text=Smartwatch' },
                { id: 5, name: 'Teclado Mecánico RGB', price: 95.00, imageUrl: 'https://placehold.co/400x300/EBF5FF/737373?text=Teclado' },
                { id: 6, name: 'Mouse Gamer Pro', price: 60.00, imageUrl: 'https://placehold.co/400x300/EBF5FF/737373?text=Mouse' },
                { id: 7, name: 'Tablet 10"', price: 450.00, imageUrl: 'https://placehold.co/400x300/EBF5FF/737373?text=Tablet' },
                { id: 8, name: 'Cámara DSLR', price: 980.25, imageUrl: 'https://placehold.co/400x300/EBF5FF/737373?text=Cámara' },
            ];
            // --- FIN DE LA CONFIGURACIÓN ---

            let cart = [];

            const productList = document.getElementById('product-list');
            const cartItemsContainer = document.getElementById('cart-items');
            const cartTotalElement = document.getElementById('cart-total');
            const checkoutButton = document.getElementById('checkout-button');
            const searchBar = document.getElementById('search-bar');

            // Función para mostrar los productos en la página
            function renderProducts(productsToRender = products) {
                productList.innerHTML = '';
                if (productsToRender.length === 0) {
                    productList.innerHTML = `<p class="text-gray-500 col-span-full">No se encontraron productos que coincidan con tu búsqueda.</p>`;
                    return;
                }
                productsToRender.forEach(product => {
                    const productCard = `
                        <div class="product-card bg-white rounded-lg shadow-md overflow-hidden flex flex-col">
                            <img src="${product.imageUrl}" alt="${product.name}" class="w-full h-48 object-cover">
                            <div class="p-4 flex flex-col flex-grow">
                                <h3 class="text-lg font-semibold text-gray-800 mb-2">${product.name}</h3>
                                <p class="text-xl font-bold text-blue-600 mb-4 mt-auto">$${product.price.toFixed(2)}</p>
                                <button data-id="${product.id}" class="add-to-cart-btn mt-auto w-full bg-blue-500 text-white py-2 rounded-lg font-semibold hover:bg-blue-600 transition-colors flex items-center justify-center gap-2">
                                    <i class="fas fa-cart-plus"></i>Añadir al Carrito
                                </button>
                            </div>
                        </div>
                    `;
                    productList.innerHTML += productCard;
                });
            }

            // Función para mostrar el carrito de compras
            function renderCart() {
                cartItemsContainer.innerHTML = '';
                if (cart.length === 0) {
                    cartItemsContainer.innerHTML = '<p class="text-gray-500">Tu carrito está vacío.</p>';
                    checkoutButton.disabled = true;
                    cartTotalElement.textContent = '$0.00';
                    return;
                }

                let total = 0;
                cart.forEach(item => {
                    total += item.price * item.quantity;
                    const cartItemHTML = `
                        <div class="flex justify-between items-center mb-4 pb-2 border-b">
                            <div>
                                <h4 class="font-semibold">${item.name}</h4>
                                <p class="text-sm text-gray-600">$${item.price.toFixed(2)}</p>
                            </div>
                            <div class="flex items-center gap-2">
                                <button data-id="${item.id}" class="quantity-change bg-gray-200 px-2 rounded-md hover:bg-gray-300">-</button>
                                <span>${item.quantity}</span>
                                <button data-id="${item.id}" class="quantity-change bg-gray-200 px-2 rounded-md hover:bg-gray-300">+</button>
                                <button data-id="${item.id}" class="remove-from-cart text-red-500 hover:text-red-700"><i class="fas fa-trash"></i></button>
                            </div>
                        </div>
                    `;
                    cartItemsContainer.innerHTML += cartItemHTML;
                });

                cartTotalElement.textContent = `$${total.toFixed(2)}`;
                checkoutButton.disabled = false;
            }

            // Función para añadir productos al carrito
            function addToCart(productId) {
                const product = products.find(p => p.id === productId);
                const cartItem = cart.find(item => item.id === productId);

                if (cartItem) {
                    cartItem.quantity++;
                } else {
                    cart.push({ ...product, quantity: 1 });
                }
                showToast();
                renderCart();
            }

            // Función para cambiar la cantidad o eliminar
            function updateCart(productId, action) {
                const cartItemIndex = cart.findIndex(item => item.id === productId);
                if (cartItemIndex === -1) return;

                const cartItem = cart[cartItemIndex];

                if (action === '+') {
                    cartItem.quantity++;
                } else if (action === '-') {
                    cartItem.quantity--;
                    if (cartItem.quantity === 0) {
                        cart.splice(cartItemIndex, 1);
                    }
                } else if (action === 'remove') {
                    cart.splice(cartItemIndex, 1);
                }
                
                renderCart();
            }

            // Función de búsqueda de productos
            function filterProducts() {
                const query = searchBar.value.toLowerCase();
                const filteredProducts = products.filter(product => product.name.toLowerCase().includes(query));
                renderProducts(filteredProducts);
            }
            
            // Función para mostrar notificación
            function showToast() {
                const toast = document.getElementById('toast');
                toast.classList.remove('opacity-0', 'translate-y-10');
                toast.classList.add('opacity-100', 'translate-y-0');
                setTimeout(() => {
                    toast.classList.remove('opacity-100', 'translate-y-0');
                    toast.classList.add('opacity-0', 'translate-y-10');
                }, 2000);
            }

            // Generar y abrir el mensaje de WhatsApp
            function checkout() {
                let message = '¡Hola! 👋 Quisiera hacer el siguiente pedido:\n\n';
                let total = 0;
                
                cart.forEach(item => {
                    const subtotal = item.price * item.quantity;
                    message += `*Producto:* ${item.name}\n`;
                    message += `*Cantidad:* ${item.quantity}\n`;
                    message += `*Subtotal:* $${subtotal.toFixed(2)}\n\n`;
                    total += subtotal;
                });
                
                message += `*TOTAL DEL PEDIDO: $${total.toFixed(2)}*`;
                
                const whatsappUrl = `https://wa.me/${tuNumeroDeWhatsapp}?text=${encodeURIComponent(message)}`;
                
                window.open(whatsappUrl, '_blank');
            }

            // --- EVENT LISTENERS ---
            productList.addEventListener('click', (e) => {
                if (e.target.classList.contains('add-to-cart-btn') || e.target.closest('.add-to-cart-btn')) {
                    const button = e.target.closest('.add-to-cart-btn');
                    const productId = parseInt(button.dataset.id);
                    addToCart(productId);
                }
            });

            cartItemsContainer.addEventListener('click', e => {
                const target = e.target;
                const button = target.closest('button');
                if (!button) return;

                const productId = parseInt(button.dataset.id);
                if (button.classList.contains('quantity-change')) {
                    const action = button.textContent;
                    updateCart(productId, action);
                } else if (button.classList.contains('remove-from-cart')) {
                    updateCart(productId, 'remove');
                }
            });
            
            searchBar.addEventListener('input', filterProducts);

            checkoutButton.addEventListener('click', checkout);

            // Inicialización de la aplicación
            renderProducts();
            renderCart();
        });
    </script>
</body>
</html># Innoa-Tech
