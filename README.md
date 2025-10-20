<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nexus Prime - Supermarket Management System</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.2/css/all.min.css">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/chart.js@4.0.0/dist/chart.min.css">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/apexcharts@3.41.0/dist/apexcharts.min.css">
    <style id="app-style">
        :root {
            --primary: #3498db;
            --secondary: #2ecc71;
            --danger: #e74c3c;
            --warning: #f39c12;
            --info: #1abc9c;
            --dark: #34495e;
            --light: #ecf0f1;
            --sidebar-width: 280px;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f8f9fa;
            overflow-x: hidden;
            margin: 0;
            padding: 0;
        }

        /* Sidebar */
        .sidebar {
            position: fixed;
            left: 0;
            top: 0;
            bottom: 0;
            width: var(--sidebar-width);
            background: linear-gradient(180deg, var(--dark) 0%, #2c3e50 100%);
            color: white;
            z-index: 1000;
            transition: all 0.3s;
            box-shadow: 4px 0 10px rgba(0, 0, 0, 0.1);
        }

        .sidebar-collapsed {
            left: calc(-1 * var(--sidebar-width) + 60px);
        }

        .sidebar-header {
            padding: 1.5rem;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .sidebar-logo {
            font-size: 1.5rem;
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .sidebar-logo i {
            color: var(--secondary);
        }

        .sidebar-toggle {
            background: none;
            border: none;
            color: white;
            font-size: 1.2rem;
            cursor: pointer;
        }

        .role-switcher {
            padding: 0.5rem 1.5rem;
            background-color: rgba(255, 255, 255, 0.1);
            margin: 0 1.5rem 1.5rem;
            border-radius: 8px;
        }

        .role-switcher select {
            width: 100%;
            background-color: transparent;
            color: white;
            border: none;
            padding: 0.5rem 0;
            outline: none;
            cursor: pointer;
            font-size: 0.9rem;
        }

        .role-switcher select option {
            background-color: var(--dark);
            color: white;
        }

        .sidebar-nav {
            padding: 0 1.5rem;
        }

        .nav-item {
            margin-bottom: 0.5rem;
        }

        .nav-link {
            color: rgba(255, 255, 255, 0.8);
            padding: 0.75rem 1rem;
            border-radius: 8px;
            display: flex;
            align-items: center;
            gap: 12px;
            text-decoration: none;
            transition: all 0.3s;
        }

        .nav-link:hover, .nav-link.active {
            color: white;
            background-color: rgba(255, 255, 255, 0.1);
        }

        .nav-link i {
            width: 20px;
            text-align: center;
        }

        /* Main Content */
        .main-content {
            margin-left: var(--sidebar-width);
            padding: 0;
            transition: all 0.3s;
        }

        .main-content.expanded {
            margin-left: 60px;
        }

        .content-wrapper {
            padding: 2rem;
            min-height: calc(100vh - 70px);
        }

        /* Topbar */
        .topbar {
            background-color: white;
            height: 70px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 2rem;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
        }

        .search-bar {
            width: 300px;
        }

        .search-bar input {
            border-radius: 20px;
            padding-left: 2.5rem;
        }

        .search-bar i {
            position: absolute;
            left: 1rem;
            top: 50%;
            transform: translateY(-50%);
            color: #6c757d;
        }

        .topbar-right {
            display: flex;
            align-items: center;
            gap: 1.5rem;
        }

        .notification-bell {
            position: relative;
            cursor: pointer;
        }

        .notification-badge {
            position: absolute;
            top: -8px;
            right: -8px;
            background-color: var(--danger);
            color: white;
            border-radius: 50%;
            width: 18px;
            height: 18px;
            font-size: 0.7rem;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .user-menu {
            display: flex;
            align-items: center;
            gap: 10px;
            cursor: pointer;
        }

        .user-avatar {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: var(--primary);
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 500;
        }

        /* Dashboard Cards */
        .dashboard-card {
            background-color: white;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
            padding: 1.5rem;
            height: 100%;
            transition: all 0.3s;
        }

        .dashboard-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1rem;
        }

        .card-title {
            font-size: 1.1rem;
            font-weight: 600;
            margin: 0;
        }

        .card-icon {
            width: 45px;
            height: 45px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
        }

        .bg-primary-soft {
            background-color: rgba(52, 152, 219, 0.15);
            color: var(--primary);
        }

        .bg-success-soft {
            background-color: rgba(46, 204, 113, 0.15);
            color: var(--secondary);
        }

        .bg-warning-soft {
            background-color: rgba(243, 156, 18, 0.15);
            color: var(--warning);
        }

        .bg-danger-soft {
            background-color: rgba(231, 76, 60, 0.15);
            color: var(--danger);
        }

        .card-value {
            font-size: 1.8rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
        }

        .card-subtitle {
            font-size: 0.85rem;
            color: #6c757d;
        }

        /* Charts */
        .chart-container {
            width: 100%;
            height: 250px;
        }

        /* Tables */
        .custom-table {
            border-collapse: separate;
            border-spacing: 0;
            width: 100%;
        }

        .custom-table th {
            background-color: #f8f9fa;
            padding: 1rem;
            font-weight: 600;
            color: #495057;
        }

        .custom-table td {
            padding: 1rem;
            vertical-align: middle;
        }

        .custom-table tbody tr:hover {
            background-color: #f8f9fa;
        }

        .status-badge {
            padding: 0.35rem 0.75rem;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 600;
        }

        .status-badge.active {
            background-color: rgba(46, 204, 113, 0.15);
            color: var(--secondary);
        }

        .status-badge.pending {
            background-color: rgba(243, 156, 18, 0.15);
            color: var(--warning);
        }

        .status-badge.critical {
            background-color: rgba(231, 76, 60, 0.15);
            color: var(--danger);
        }

        /* Task List */
        .task-item {
            display: flex;
            align-items: center;
            padding: 0.75rem 0;
            border-bottom: 1px solid #eee;
        }

        .task-checkbox {
            margin-right: 1rem;
        }

        .task-content {
            flex-grow: 1;
        }

        .task-title {
            font-weight: 500;
            margin-bottom: 0.25rem;
        }

        .task-meta {
            display: flex;
            gap: 1rem;
            font-size: 0.8rem;
            color: #6c757d;
        }

        /* IoT Devices */
        .device-card {
            background-color: white;
            border-radius: 12px;
            padding: 1.25rem;
            position: relative;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
        }

        .device-icon {
            font-size: 1.5rem;
            margin-bottom: 1rem;
        }

        .device-name {
            font-weight: 600;
            margin-bottom: 0.5rem;
        }

        .device-status {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            font-size: 0.85rem;
        }

        .status-indicator {
            width: 10px;
            height: 10px;
            border-radius: 50%;
        }

        .status-online {
            background-color: var(--secondary);
        }

        .status-warning {
            background-color: var(--warning);
        }

        .status-offline {
            background-color: var(--danger);
        }

        /* Product Catalog */
        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            gap: 1.5rem;
        }

        .product-card {
            background-color: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
            transition: all 0.3s;
        }

        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }

        .product-image {
            height: 180px;
            background-size: cover;
            background-position: center;
        }

        .product-info {
            padding: 1rem;
        }

        .product-category {
            font-size: 0.8rem;
            color: #6c757d;
            margin-bottom: 0.5rem;
        }

        .product-title {
            font-weight: 600;
            margin-bottom: 0.5rem;
            font-size: 1rem;
        }

        .product-price {
            font-weight: 700;
            color: var(--primary);
            margin-bottom: 1rem;
        }

        .product-actions {
            display: flex;
            justify-content: space-between;
        }

        /* POS System */
        .pos-container {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 1.5rem;
            height: calc(100vh - 170px);
        }

        .pos-products {
            overflow-y: auto;
            padding-right: 0.5rem;
        }

        .pos-cart {
            background-color: white;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
            display: flex;
            flex-direction: column;
        }

        .pos-cart-header {
            padding: 1.5rem;
            border-bottom: 1px solid #eee;
        }

        .pos-cart-items {
            flex-grow: 1;
            overflow-y: auto;
            padding: 1.5rem;
        }

        .pos-cart-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding-bottom: 1rem;
            margin-bottom: 1rem;
            border-bottom: 1px solid #eee;
        }

        .pos-item-info {
            flex-grow: 1;
        }

        .pos-item-title {
            font-weight: 500;
            margin-bottom: 0.25rem;
        }

        .pos-item-price {
            color: #6c757d;
            font-size: 0.9rem;
        }

        .pos-item-quantity {
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .pos-quantity-btn {
            width: 25px;
            height: 25px;
            border-radius: 50%;
            border: 1px solid #dee2e6;
            display: flex;
            align-items: center;
            justify-content: center;
            background-color: white;
            cursor: pointer;
        }

        .pos-cart-total {
            padding: 1.5rem;
            border-top: 1px solid #eee;
        }

        .pos-total-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 0.5rem;
        }

        .pos-grand-total {
            font-size: 1.25rem;
            font-weight: 700;
            margin-top: 1rem;
        }

        /* Barcode Scanner */
        .barcode-scanner {
            background-color: white;
            border-radius: 12px;
            padding: 1.5rem;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
            margin-bottom: 1.5rem;
        }

        .scanner-input {
            position: relative;
        }

        .scanner-input input {
            padding-left: 3rem;
        }

        .scanner-input i {
            position: absolute;
            left: 1rem;
            top: 50%;
            transform: translateY(-50%);
            color: #6c757d;
        }

        /* Shopping Cart */
        .shopping-cart-widget {
            background-color: white;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
            padding: 1.5rem;
            position: sticky;
            top: 90px;
        }

        .cart-item {
            display: flex;
            align-items: center;
            margin-bottom: 1rem;
            padding-bottom: 1rem;
            border-bottom: 1px solid #eee;
        }

        .cart-item-image {
            width: 60px;
            height: 60px;
            border-radius: 8px;
            background-size: cover;
            background-position: center;
            margin-right: 1rem;
        }

        .cart-item-details {
            flex-grow: 1;
        }

        .cart-item-name {
            font-weight: 500;
            margin-bottom: 0.25rem;
        }

        .cart-item-price {
            color: var(--primary);
            font-weight: 600;
        }

        .cart-item-quantity {
            width: 50px;
            text-align: center;
        }

        .cart-item-remove {
            color: var(--danger);
            cursor: pointer;
            margin-left: 1rem;
        }

        /* Loyalty Widget */
        .loyalty-widget {
            background: linear-gradient(135deg, var(--primary) 0%, #2980b9 100%);
            border-radius: 12px;
            padding: 1.5rem;
            color: white;
            margin-bottom: 1.5rem;
            position: relative;
            overflow: hidden;
        }

        .loyalty-pattern {
            position: absolute;
            top: 0;
            right: 0;
            bottom: 0;
            left: 0;
            background-image: radial-gradient(rgba(255, 255, 255, 0.1) 2px, transparent 2px);
            background-size: 30px 30px;
            opacity: 0.5;
        }

        .loyalty-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1rem;
            position: relative;
        }

        .loyalty-points {
            font-size: 2rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
            position: relative;
        }

        /* Responsive */
        @media (max-width: 992px) {
            .sidebar {
                left: calc(-1 * var(--sidebar-width));
            }
            
            .sidebar.show {
                left: 0;
            }
            
            .main-content {
                margin-left: 0;
            }
            
            .pos-container {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 768px) {
            .product-grid {
                grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
            }
            
            .content-wrapper {
                padding: 1.5rem;
            }
        }

        /* Role-specific views */
        .view-container {
            display: none;
        }

        .view-container.active {
            display: block;
        }

        /* Loading States */
        .skeleton {
            background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
            background-size: 200% 100%;
            animation: loading 1.5s infinite;
            border-radius: 4px;
        }

        @keyframes loading {
            0% {
                background-position: 200% 0;
            }
            100% {
                background-position: -200% 0;
            }
        }

        .skeleton-card {
            height: 130px;
        }

        .skeleton-text {
            height: 15px;
            margin-bottom: 8px;
            width: 100%;
        }

        .skeleton-text.short {
            width: 60%;
        }

        /* Tooltips and Modals */
        .custom-tooltip {
            position: relative;
            cursor: pointer;
        }

        .custom-tooltip:hover::after {
            content: attr(data-tooltip);
            position: absolute;
            bottom: 100%;
            left: 50%;
            transform: translateX(-50%);
            background-color: var(--dark);
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            font-size: 0.8rem;
            white-space: nowrap;
            z-index: 1000;
        }

        .modal-backdrop {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: rgba(0, 0, 0, 0.5);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 2000;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.3s;
        }

        .modal-backdrop.show {
            opacity: 1;
            pointer-events: auto;
        }

        .custom-modal {
            background-color: white;
            border-radius: 12px;
            width: 90%;
            max-width: 500px;
            max-height: 90vh;
            overflow-y: auto;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
            transform: translateY(20px);
            opacity: 0;
            transition: all 0.3s;
        }

        .modal-backdrop.show .custom-modal {
            transform: translateY(0);
            opacity: 1;
        }

        .modal-header {
            padding: 1.5rem;
            border-bottom: 1px solid #eee;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .modal-close {
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
        }

        .modal-body {
            padding: 1.5rem;
        }

        .modal-footer {
            padding: 1.5rem;
            border-top: 1px solid #eee;
            display: flex;
            justify-content: flex-end;
            gap: 1rem;
        }
    </style>
</head>
<body>
    <!-- Sidebar -->
    <div class="sidebar" id="sidebar">
        <div class="sidebar-header">
            <div class="sidebar-logo">
                <i class="fas fa-store"></i>
                <span>Nexus Prime</span>
            </div>
            <button class="sidebar-toggle" id="sidebar-toggle">
                <i class="fas fa-bars"></i>
            </button>
        </div>
        
        <div class="role-switcher">
            <select id="role-select">
                <option value="store-manager">Store Manager</option>
                <option value="it-operations">IT/Operations</option>
                <option value="floor-staff">Floor Staff</option>
                <option value="customer">Customer</option>
            </select>
        </div>
        
        <!-- Store Manager Navigation -->
        <div class="sidebar-nav" id="store-manager-nav">
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link active" data-view="dashboard">
                    <i class="fas fa-chart-line"></i>
                    <span>Dashboard</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="inventory">
                    <i class="fas fa-boxes"></i>
                    <span>Inventory</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="staff">
                    <i class="fas fa-users"></i>
                    <span>Staff Management</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="analytics">
                    <i class="fas fa-chart-bar"></i>
                    <span>Analytics</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="reports">
                    <i class="fas fa-file-alt"></i>
                    <span>Reports</span>
                </a>
            </div>
        </div>
        
        <!-- IT/Operations Navigation -->
        <div class="sidebar-nav" id="it-operations-nav" style="display: none;">
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link active" data-view="system-status">
                    <i class="fas fa-server"></i>
                    <span>System Status</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="iot-devices">
                    <i class="fas fa-network-wired"></i>
                    <span>IoT Devices</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="energy-management">
                    <i class="fas fa-bolt"></i>
                    <span>Energy Management</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="security">
                    <i class="fas fa-shield-alt"></i>
                    <span>Security Systems</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="maintenance">
                    <i class="fas fa-tools"></i>
                    <span>Maintenance</span>
                </a>
            </div>
        </div>
        
        <!-- Floor Staff Navigation -->
        <div class="sidebar-nav" id="floor-staff-nav" style="display: none;">
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link active" data-view="tasks">
                    <i class="fas fa-tasks"></i>
                    <span>My Tasks</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="pos">
                    <i class="fas fa-cash-register"></i>
                    <span>Point of Sale</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="customer-service">
                    <i class="fas fa-headset"></i>
                    <span>Customer Service</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="schedule">
                    <i class="fas fa-calendar-alt"></i>
                    <span>My Schedule</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="training">
                    <i class="fas fa-graduation-cap"></i>
                    <span>Training Portal</span>
                </a>
            </div>
        </div>
        
        <!-- Customer Navigation -->
        <div class="sidebar-nav" id="customer-nav" style="display: none;">
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link active" data-view="product-catalog">
                    <i class="fas fa-shopping-bag"></i>
                    <span>Shop Products</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="my-orders">
                    <i class="fas fa-box"></i>
                    <span>My Orders</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="loyalty-rewards">
                    <i class="fas fa-award"></i>
                    <span>Loyalty Rewards</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="store-info">
                    <i class="fas fa-info-circle"></i>
                    <span>Store Information</span>
                </a>
            </div>
            <div class="nav-item">
                <a href="javascript:void(0)" class="nav-link" data-view="help-support">
                    <i class="fas fa-question-circle"></i>
                    <span>Help & Support</span>
                </a>
            </div>
        </div>
    </div>
    
    <!-- Main Content -->
    <div class="main-content" id="main-content">
        <!-- Topbar -->
        <div class="topbar">
            <div class="search-bar position-relative">
                <i class="fas fa-search"></i>
                <input type="text" class="form-control" placeholder="Search...">
            </div>
            
            <div class="topbar-right">
                <div class="notification-bell">
                    <i class="fas fa-bell fa-lg"></i>
                    <span class="notification-badge">3</span>
                </div>
                
                <div class="user-menu">
                    <div class="user-avatar">
                        <i class="fas fa-user"></i>
                    </div>
                    <div class="user-info d-none d-md-block">
                        <div class="user-name">John Doe</div>
                        <div class="user-role" id="current-role">Store Manager</div>
                    </div>
                </div>
            </div>
        </div>
        
        <div class="content-wrapper">
            <!-- Store Manager Views -->
            <div class="view-container active" id="dashboard-view">
                <h2 class="mb-4">Dashboard Overview</h2>
                <div class="row g-4">
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-primary-soft">
                                    <i class="fas fa-chart-pie"></i>
                                </div>
                                <h5 class="card-title">Today's Sales</h5>
                            </div>
                            <div class="card-value">$24,580</div>
                            <div class="card-subtitle">
                                <i class="fas fa-arrow-up text-success"></i> 12.5% from yesterday
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-success-soft">
                                    <i class="fas fa-users"></i>
                                </div>
                                <h5 class="card-title">Customer Visits</h5>
                            </div>
                            <div class="card-value">1,458</div>
                            <div class="card-subtitle">
                                <i class="fas fa-arrow-up text-success"></i> 8.3% from yesterday
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-warning-soft">
                                    <i class="fas fa-boxes"></i>
                                </div>
                                <h5 class="card-title">Low Stock Items</h5>
                            </div>
                            <div class="card-value">42</div>
                            <div class="card-subtitle">
                                <i class="fas fa-arrow-up text-danger"></i> 15% from yesterday
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-danger-soft">
                                    <i class="fas fa-exclamation-triangle"></i>
                                </div>
                                <h5 class="card-title">Alerts</h5>
                            </div>
                            <div class="card-value">8</div>
                            <div class="card-subtitle">
                                3 critical, 5 warnings
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="row g-4 mt-4">
                    <div class="col-lg-8">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <h5 class="card-title">Sales Analytics</h5>
                                <div class="dropdown">
                                    <button class="btn btn-sm btn-outline-secondary dropdown-toggle" type="button" id="salesFilterDropdown" data-bs-toggle="dropdown" aria-expanded="false">
                                        This Week
                                    </button>
                                    <ul class="dropdown-menu" aria-labelledby="salesFilterDropdown">
                                        <li><a class="dropdown-item" href="javascript:void(0)">Today</a></li>
                                        <li><a class="dropdown-item" href="javascript:void(0)">This Week</a></li>
                                        <li><a class="dropdown-item" href="javascript:void(0)">This Month</a></li>
                                        <li><a class="dropdown-item" href="javascript:void(0)">This Year</a></li>
                                    </ul>
                                </div>
                            </div>
                            <div class="chart-container">
                                <canvas id="salesChart"></canvas>
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-lg-4">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <h5 class="card-title">Top Selling Categories</h5>
                                <div class="dropdown">
                                    <button class="btn btn-sm btn-outline-secondary dropdown-toggle" type="button" id="categoryFilterDropdown" data-bs-toggle="dropdown" aria-expanded="false">
                                        This Month
                                    </button>
                                    <ul class="dropdown-menu" aria-labelledby="categoryFilterDropdown">
                                        <li><a class="dropdown-item" href="javascript:void(0)">Today</a></li>
                                        <li><a class="dropdown-item" href="javascript:void(0)">This Week</a></li>
                                        <li><a class="dropdown-item" href="javascript:void(0)">This Month</a></li>
                                        <li><a class="dropdown-item" href="javascript:void(0)">This Year</a></li>
                                    </ul>
                                </div>
                            </div>
                            <div class="chart-container">
                                <canvas id="categoryChart"></canvas>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="row g-4 mt-4">
                    <div class="col-lg-6">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <h5 class="card-title">Pending Orders</h5>
                                <a href="javascript:void(0)" class="btn btn-sm btn-primary">View All</a>
                            </div>
                            <div class="table-responsive">
                                <table class="custom-table">
                                    <thead>
                                        <tr>
                                            <th>Order ID</th>
                                            <th>Customer</th>
                                            <th>Amount</th>
                                            <th>Status</th>
                                        </tr>
                                    </thead>
                                    <tbody>
                                        <tr>
                                            <td>#ORD-7893</td>
                                            <td>Michael Brown</td>
                                            <td>$156.00</td>
                                            <td><span class="status-badge pending">Processing</span></td>
                                        </tr>
                                        <tr>
                                            <td>#ORD-7894</td>
                                            <td>Sarah Williams</td>
                                            <td>$89.50</td>
                                            <td><span class="status-badge pending">Processing</span></td>
                                        </tr>
                                        <tr>
                                            <td>#ORD-7895</td>
                                            <td>David Miller</td>
                                            <td>$245.75</td>
                                            <td><span class="status-badge active">Ready</span></td>
                                        </tr>
                                        <tr>
                                            <td>#ORD-7896</td>
                                            <td>Emma Wilson</td>
                                            <td>$112.25</td>
                                            <td><span class="status-badge pending">Processing</span></td>
                                        </tr>
                                    </tbody>
                                </table>
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-lg-6">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <h5 class="card-title">Staff Schedule Today</h5>
                                <a href="javascript:void(0)" class="btn btn-sm btn-primary">Full Schedule</a>
                            </div>
                            <div class="table-responsive">
                                <table class="custom-table">
                                    <thead>
                                        <tr>
                                            <th>Employee</th>
                                            <th>Department</th>
                                            <th>Shift</th>
                                            <th>Status</th>
                                        </tr>
                                    </thead>
                                    <tbody>
                                        <tr>
                                            <td>John Smith</td>
                                            <td>Fresh Produce</td>
                                            <td>08:00 - 16:00</td>
                                            <td><span class="status-badge active">On Shift</span></td>
                                        </tr>
                                        <tr>
                                            <td>Lisa Johnson</td>
                                            <td>Bakery</td>
                                            <td>06:00 - 14:00</td>
                                            <td><span class="status-badge active">On Shift</span></td>
                                        </tr>
                                        <tr>
                                            <td>Robert Davis</td>
                                            <td>Customer Service</td>
                                            <td>10:00 - 18:00</td>
                                            <td><span class="status-badge pending">Arriving</span></td>
                                        </tr>
                                        <tr>
                                            <td>Jessica Taylor</td>
                                            <td>Electronics</td>
                                            <td>12:00 - 20:00</td>
                                            <td><span class="status-badge pending">Arriving</span></td>
                                        </tr>
                                    </tbody>
                                </table>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="view-container" id="inventory-view">
                <div class="d-flex justify-content-between align-items-center mb-4">
                    <h2>Inventory Management</h2>
                    <div class="d-flex gap-2">
                        <button class="btn btn-outline-primary">
                            <i class="fas fa-filter me-2"></i> Filter
                        </button>
                        <button class="btn btn-primary">
                            <i class="fas fa-plus me-2"></i> Add New Product
                        </button>
                    </div>
                </div>
                
                <div class="dashboard-card mb-4">
                    <div class="row g-3">
                        <div class="col-md-3">
                            <div class="input-group">
                                <span class="input-group-text"><i class="fas fa-search"></i></span>
                                <input type="text" class="form-control" placeholder="Search products...">
                            </div>
                        </div>
                        <div class="col-md-3">
                            <select class="form-select">
                                <option selected>All Categories</option>
                                <option>Fresh Produce</option>
                                <option>Dairy & Eggs</option>
                                <option>Bakery</option>
                                <option>Meat & Seafood</option>
                                <option>Electronics</option>
                                <option>Home & Kitchen</option>
                                <option>Health & Beauty</option>
                            </select>
                        </div>
                        <div class="col-md-3">
                            <select class="form-select">
                                <option selected>All Locations</option>
                                <option>Main Floor</option>
                                <option>Second Floor</option>
                                <option>Warehouse</option>
                                <option>Cold Storage</option>
                            </select>
                        </div>
                        <div class="col-md-3">
                            <select class="form-select">
                                <option selected>Stock Status</option>
                                <option>In Stock</option>
                                <option>Low Stock</option>
                                <option>Out of Stock</option>
                                <option>Incoming</option>
                            </select>
                        </div>
                    </div>
                </div>
                
                <div class="dashboard-card">
                    <div class="table-responsive">
                        <table class="custom-table">
                            <thead>
                                <tr>
                                    <th>
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" value="" id="selectAllProducts">
                                            <label class="form-check-label" for="selectAllProducts"></label>
                                        </div>
                                    </th>
                                    <th>Product Name</th>
                                    <th>SKU</th>
                                    <th>Category</th>
                                    <th>Stock</th>
                                    <th>Price</th>
                                    <th>Status</th>
                                    <th>Actions</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr>
                                    <td>
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" value="">
                                        </div>
                                    </td>
                                    <td>Organic Bananas</td>
                                    <td>FP-1234</td>
                                    <td>Fresh Produce</td>
                                    <td>145 bunches</td>
                                    <td>$2.99/bunch</td>
                                    <td><span class="status-badge active">In Stock</span></td>
                                    <td>
                                        <div class="btn-group">
                                            <button class="btn btn-sm btn-outline-primary"><i class="fas fa-edit"></i></button>
                                            <button class="btn btn-sm btn-outline-danger"><i class="fas fa-trash"></i></button>
                                        </div>
                                    </td>
                                </tr>
                                <tr>
                                    <td>
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" value="">
                                        </div>
                                    </td>
                                    <td>Whole Milk</td>
                                    <td>DR-5678</td>
                                    <td>Dairy & Eggs</td>
                                    <td>38 gallons</td>
                                    <td>$3.49/gallon</td>
                                    <td><span class="status-badge pending">Low Stock</span></td>
                                    <td>
                                        <div class="btn-group">
                                            <button class="btn btn-sm btn-outline-primary"><i class="fas fa-edit"></i></button>
                                            <button class="btn btn-sm btn-outline-danger"><i class="fas fa-trash"></i></button>
                                        </div>
                                    </td>
                                </tr>
                                <tr>
                                    <td>
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" value="">
                                        </div>
                                    </td>
                                    <td>Smart 4K TV - 55"</td>
                                    <td>EL-9012</td>
                                    <td>Electronics</td>
                                    <td>12 units</td>
                                    <td>$499.99/unit</td>
                                    <td><span class="status-badge active">In Stock</span></td>
                                    <td>
                                        <div class="btn-group">
                                            <button class="btn btn-sm btn-outline-primary"><i class="fas fa-edit"></i></button>
                                            <button class="btn btn-sm btn-outline-danger"><i class="fas fa-trash"></i></button>
                                        </div>
                                    </td>
                                </tr>
                                <tr>
                                    <td>
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" value="">
                                        </div>
                                    </td>
                                    <td>Premium Ground Coffee</td>
                                    <td>GR-3456</td>
                                    <td>Beverages</td>
                                    <td>0 bags</td>
                                    <td>$12.99/bag</td>
                                    <td><span class="status-badge critical">Out of Stock</span></td>
                                    <td>
                                        <div class="btn-group">
                                            <button class="btn btn-sm btn-outline-primary"><i class="fas fa-edit"></i></button>
                                            <button class="btn btn-sm btn-outline-danger"><i class="fas fa-trash"></i></button>
                                        </div>
                                    </td>
                                </tr>
                                <tr>
                                    <td>
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" value="">
                                        </div>
                                    </td>
                                    <td>Artisanal Sourdough Bread</td>
                                    <td>BK-7890</td>
                                    <td>Bakery</td>
                                    <td>25 loaves</td>
                                    <td>$4.99/loaf</td>
                                    <td><span class="status-badge active">In Stock</span></td>
                                    <td>
                                        <div class="btn-group">
                                            <button class="btn btn-sm btn-outline-primary"><i class="fas fa-edit"></i></button>
                                            <button class="btn btn-sm btn-outline-danger"><i class="fas fa-trash"></i></button>
                                        </div>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                    
                    <div class="d-flex justify-content-between align-items-center mt-4">
                        <div>
                            <span>Showing 1 to 5 of 256 entries</span>
                        </div>
                        <nav aria-label="Product pagination">
                            <ul class="pagination">
                                <li class="page-item disabled">
                                    <a class="page-link" href="javascript:void(0)" tabindex="-1" aria-disabled="true">Previous</a>
                                </li>
                                <li class="page-item active"><a class="page-link" href="javascript:void(0)">1</a></li>
                                <li class="page-item"><a class="page-link" href="javascript:void(0)">2</a></li>
                                <li class="page-item"><a class="page-link" href="javascript:void(0)">3</a></li>
                                <li class="page-item">
                                    <a class="page-link" href="javascript:void(0)">Next</a>
                                </li>
                            </ul>
                        </nav>
                    </div>
                </div>
            </div>
            
            <!-- IT/Operations Views -->
            <div class="view-container" id="system-status-view">
                <h2 class="mb-4">System Status</h2>
                
                <div class="row g-4">
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-success-soft">
                                    <i class="fas fa-server"></i>
                                </div>
                                <h5 class="card-title">Main Server</h5>
                            </div>
                            <div class="card-value">
                                <span class="badge bg-success">Online</span>
                            </div>
                            <div class="card-subtitle">
                                CPU: 23% | RAM: 42% | Disk: 38%
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-success-soft">
                                    <i class="fas fa-database"></i>
                                </div>
                                <h5 class="card-title">Database</h5>
                            </div>
                            <div class="card-value">
                                <span class="badge bg-success">Online</span>
                            </div>
                            <div class="card-subtitle">
                                Queries: 342/min | Latency: 12ms
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-warning-soft">
                                    <i class="fas fa-wifi"></i>
                                </div>
                                <h5 class="card-title">Network</h5>
                            </div>
                            <div class="card-value">
                                <span class="badge bg-warning">Degraded</span>
                            </div>
                            <div class="card-subtitle">
                                Download: 85Mbps | Upload: 42Mbps
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-success-soft">
                                    <i class="fas fa-cloud"></i>
                                </div>
                                <h5 class="card-title">Cloud Services</h5>
                            </div>
                            <div class="card-value">
                                <span class="badge bg-success">Online</span>
                            </div>
                            <div class="card-subtitle">
                                All services operational
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="row g-4 mt-4">
                    <div class="col-lg-8">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <h5 class="card-title">System Performance</h5>
                                <div class="dropdown">
                                    <button class="btn btn-sm btn-outline-secondary dropdown-toggle" type="button" id="performanceDropdown" data-bs-toggle="dropdown" aria-expanded="false">
                                        Last 24 Hours
                                    </button>
                                    <ul class="dropdown-menu" aria-labelledby="performanceDropdown">
                                        <li><a class="dropdown-item" href="javascript:void(0)">Last Hour</a></li>
                                        <li><a class="dropdown-item" href="javascript:void(0)">Last 24 Hours</a></li>
                                        <li><a class="dropdown-item" href="javascript:void(0)">Last 7 Days</a></li>
                                        <li><a class="dropdown-item" href="javascript:void(0)">Last 30 Days</a></li>
                                    </ul>
                                </div>
                            </div>
                            <div class="chart-container">
                                <canvas id="systemPerformanceChart"></canvas>
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-lg-4">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <h5 class="card-title">System Alerts</h5>
                                <button class="btn btn-sm btn-outline-secondary">
                                    <i class="fas fa-cog"></i>
                                </button>
                            </div>
                            <div class="alerts-container">
                                <div class="alert alert-danger d-flex align-items-center mb-3" role="alert">
                                    <i class="fas fa-exclamation-triangle me-2"></i>
                                    <div>
                                        <strong>Critical:</strong> Backup system failure on Backup Server 2.
                                        <div class="small text-muted mt-1">3 hours ago</div>
                                    </div>
                                </div>
                                
                                <div class="alert alert-warning d-flex align-items-center mb-3" role="alert">
                                    <i class="fas fa-exclamation-circle me-2"></i>
                                    <div>
                                        <strong>Warning:</strong> Network bandwidth reaching threshold on main gateway.
                                        <div class="small text-muted mt-1">5 hours ago</div>
                                    </div>
                                </div>
                                
                                <div class="alert alert-warning d-flex align-items-center mb-3" role="alert">
                                    <i class="fas fa-exclamation-circle me-2"></i>
                                    <div>
                                        <strong>Warning:</strong> Database query time exceeding normal parameters.
                                        <div class="small text-muted mt-1">6 hours ago</div>
                                    </div>
                                </div>
                                
                                <div class="alert alert-info d-flex align-items-center mb-0" role="alert">
                                    <i class="fas fa-info-circle me-2"></i>
                                    <div>
                                        <strong>Info:</strong> System updates scheduled for 2:00 AM tomorrow.
                                        <div class="small text-muted mt-1">1 day ago</div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="row g-4 mt-4">
                    <div class="col-12">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <h5 class="card-title">Connected Devices</h5>
                                <div class="d-flex gap-2">
                                    <button class="btn btn-sm btn-outline-primary">Refresh</button>
                                    <button class="btn btn-sm btn-primary">Add Device</button>
                                </div>
                            </div>
                            
                            <div class="table-responsive">
                                <table class="custom-table">
                                    <thead>
                                        <tr>
                                            <th>Device Name</th>
                                            <th>Type</th>
                                            <th>IP Address</th>
                                            <th>Location</th>
                                            <th>Status</th>
                                            <th>Last Active</th>
                                            <th>Actions</th>
                                        </tr>
                                    </thead>
                                    <tbody>
                                        <tr>
                                            <td>POS-Terminal-1</td>
                                            <td>Point of Sale</td>
                                            <td>192.168.1.101</td>
                                            <td>Checkout Area</td>
                                            <td><span class="status-badge active">Online</span></td>
                                            <td>Now</td>
                                            <td>
                                                <div class="btn-group">
                                                    <button class="btn btn-sm btn-outline-primary"><i class="fas fa-cog"></i></button>
                                                    <button class="btn btn-sm btn-outline-secondary"><i class="fas fa-sync"></i></button>
                                                    <button class="btn btn-sm btn-outline-danger"><i class="fas fa-power-off"></i></button>
                                                </div>
                                            </td>
                                        </tr>
                                        <tr>
                                            <td>Store-Camera-3</td>
                                            <td>Security Camera</td>
                                            <td>192.168.1.143</td>
                                            <td>Electronics Dept</td>
                                            <td><span class="status-badge active">Online</span></td>
                                            <td>Now</td>
                                            <td>
                                                <div class="btn-group">
                                                    <button class="btn btn-sm btn-outline-primary"><i class="fas fa-cog"></i></button>
                                                    <button class="btn btn-sm btn-outline-secondary"><i class="fas fa-sync"></i></button>
                                                    <button class="btn btn-sm btn-outline-danger"><i class="fas fa-power-off"></i></button>
                                                </div>
                                            </td>
                                        </tr>
                                        <tr>
                                            <td>Inventory-Scanner-2</td>
                                            <td>RFID Scanner</td>
                                            <td>192.168.1.156</td>
                                            <td>Warehouse</td>
                                            <td><span class="status-badge pending">Maintenance</span></td>
                                            <td>2 hours ago</td>
                                            <td>
                                                <div class="btn-group">
                                                    <button class="btn btn-sm btn-outline-primary"><i class="fas fa-cog"></i></button>
                                                    <button class="btn btn-sm btn-outline-secondary"><i class="fas fa-sync"></i></button>
                                                    <button class="btn btn-sm btn-outline-danger"><i class="fas fa-power-off"></i></button>
                                                </div>
                                            </td>
                                        </tr>
                                        <tr>
                                            <td>Digital-Display-5</td>
                                            <td>Information Display</td>
                                            <td>192.168.1.178</td>
                                            <td>Main Entrance</td>
                                            <td><span class="status-badge critical">Offline</span></td>
                                            <td>1 day ago</td>
                                            <td>
                                                <div class="btn-group">
                                                    <button class="btn btn-sm btn-outline-primary"><i class="fas fa-cog"></i></button>
                                                    <button class="btn btn-sm btn-outline-secondary"><i class="fas fa-sync"></i></button>
                                                    <button class="btn btn-sm btn-outline-danger"><i class="fas fa-power-off"></i></button>
                                                </div>
                                            </td>
                                        </tr>
                                    </tbody>
                                </table>
                            </div>
                            
                            <div class="d-flex justify-content-between align-items-center mt-4">
                                <div>
                                    <span>Showing 1 to 4 of 48 devices</span>
                                </div>
                                <nav aria-label="Device pagination">
                                    <ul class="pagination">
                                        <li class="page-item disabled">
                                            <a class="page-link" href="javascript:void(0)" tabindex="-1" aria-disabled="true">Previous</a>
                                        </li>
                                        <li class="page-item active"><a class="page-link" href="javascript:void(0)">1</a></li>
                                        <li class="page-item"><a class="page-link" href="javascript:void(0)">2</a></li>
                                        <li class="page-item"><a class="page-link" href="javascript:void(0)">3</a></li>
                                        <li class="page-item">
                                            <a class="page-link" href="javascript:void(0)">Next</a>
                                        </li>
                                    </ul>
                                </nav>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="view-container" id="iot-devices-view">
                <h2 class="mb-4">IoT Devices Management</h2>
                
                <div class="row g-4">
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-primary-soft">
                                    <i class="fas fa-microchip"></i>
                                </div>
                                <h5 class="card-title">Total Devices</h5>
                            </div>
                            <div class="card-value">248</div>
                            <div class="card-subtitle">
                                <i class="fas fa-arrow-up text-success"></i> 12 new since last month
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-success-soft">
                                    <i class="fas fa-check-circle"></i>
                                </div>
                                <h5 class="card-title">Online</h5>
                            </div>
                            <div class="card-value">231</div>
                            <div class="card-subtitle">
                                93% of all devices
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-warning-soft">
                                    <i class="fas fa-exclamation-triangle"></i>
                                </div>
                                <h5 class="card-title">Warning</h5>
                            </div>
                            <div class="card-value">8</div>
                            <div class="card-subtitle">
                                3% of all devices
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-danger-soft">
                                    <i class="fas fa-times-circle"></i>
                                </div>
                                <h5 class="card-title">Offline</h5>
                            </div>
                            <div class="card-value">9</div>
                            <div class="card-subtitle">
                                <i class="fas fa-arrow-down text-success"></i> Down from 14 yesterday
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="row g-4 mt-4">
                    <div class="col-lg-12">
                        <div class="dashboard-card mb-4">
                            <div class="d-flex justify-content-between align-items-center mb-4">
                                <h5 class="card-title mb-0">Device Categories</h5>
                                <div class="btn-group">
                                    <button class="btn btn-sm btn-outline-primary active">All</button>
                                    <button class="btn btn-sm btn-outline-primary">Refrigeration</button>
                                    <button class="btn btn-sm btn-outline-primary">Environment</button>
                                    <button class="btn btn-sm btn-outline-primary">Security</button>
                                    <button class="btn btn-sm btn-outline-primary">POS</button>
                                    <button class="btn btn-sm btn-outline-primary">Display</button>
                                </div>
                            </div>
                            
                            <div class="row g-4">
                                <div class="col-md-6 col-xl-3">
                                    <div class="device-card">
                                        <div class="device-icon text-primary">
                                            <i class="fas fa-snowflake"></i>
                                        </div>
                                        <h5 class="device-name">Dairy Section Refrigerator</h5>
                                        <div class="device-status mb-2">
                                            <div class="status-indicator status-online"></div>
                                            <span>Online</span>
                                        </div>
                                        <div class="device-metrics">
                                            <div class="d-flex justify-content-between mb-2">
                                                <span>Temperature:</span>
                                                <strong>36°F</strong>
                                            </div>
                                            <div class="d-flex justify-content-between">
                                                <span>Humidity:</span>
                                                <strong>42%</strong>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="col-md-6 col-xl-3">
                                    <div class="device-card">
                                        <div class="device-icon text-primary">
                                            <i class="fas fa-temperature-low"></i>
                                        </div>
                                        <h5 class="device-name">Freezer Unit 2</h5>
                                        <div class="device-status mb-2">
                                            <div class="status-indicator status-warning"></div>
                                            <span>Warning</span>
                                        </div>
                                        <div class="device-metrics">
                                            <div class="d-flex justify-content-between mb-2">
                                                <span>Temperature:</span>
                                                <strong class="text-warning">8°F</strong>
                                            </div>
                                            <div class="d-flex justify-content-between">
                                                <span>Humidity:</span>
                                                <strong>18%</strong>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="col-md-6 col-xl-3">
                                    <div class="device-card">
                                        <div class="device-icon text-primary">
                                            <i class="fas fa-fan"></i>
                                        </div>
                                        <h5 class="device-name">Main Hall HVAC</h5>
                                        <div class="device-status mb-2">
                                            <div class="status-indicator status-online"></div>
                                            <span>Online</span>
                                        </div>
                                        <div class="device-metrics">
                                            <div class="d-flex justify-content-between mb-2">
                                                <span>Temperature:</span>
                                                <strong>72°F</strong>
                                            </div>
                                            <div class="d-flex justify-content-between">
                                                <span>Air Quality:</span>
                                                <strong>Good</strong>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="col-md-6 col-xl-3">
                                    <div class="device-card">
                                        <div class="device-icon text-primary">
                                            <i class="fas fa-video"></i>
                                        </div>
                                        <h5 class="device-name">Entrance Camera</h5>
                                        <div class="device-status mb-2">
                                            <div class="status-indicator status-offline"></div>
                                            <span>Offline</span>
                                        </div>
                                        <div class="device-metrics">
                                            <div class="d-flex justify-content-between mb-2">
                                                <span>Last Online:</span>
                                                <strong>4 hours ago</strong>
                                            </div>
                                            <div class="d-flex justify-content-between">
                                                <span>Status:</span>
                                                <strong class="text-danger">Connection Error</strong>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="col-md-6 col-xl-3">
                                    <div class="device-card">
                                        <div class="device-icon text-primary">
                                            <i class="fas fa-lightbulb"></i>
                                        </div>
                                        <h5 class="device-name">Produce Section Lighting</h5>
                                        <div class="device-status mb-2">
                                            <div class="status-indicator status-online"></div>
                                            <span>Online</span>
                                        </div>
                                        <div class="device-metrics">
                                            <div class="d-flex justify-content-between mb-2">
                                                <span>Brightness:</span>
                                                <strong>85%</strong>
                                            </div>
                                            <div class="d-flex justify-content-between">
                                                <span>Energy Use:</span>
                                                <strong>420W</strong>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="col-md-6 col-xl-3">
                                    <div class="device-card">
                                        <div class="device-icon text-primary">
                                            <i class="fas fa-shopping-cart"></i>
                                        </div>
                                        <h5 class="device-name">Smart Cart #12</h5>
                                        <div class="device-status mb-2">
                                            <div class="status-indicator status-online"></div>
                                            <span>In Use</span>
                                        </div>
                                        <div class="device-metrics">
                                            <div class="d-flex justify-content-between mb-2">
                                                <span>Battery:</span>
                                                <strong>78%</strong>
                                            </div>
                                            <div class="d-flex justify-content-between">
                                                <span>Location:</span>
                                                <strong>Home & Kitchen</strong>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="col-md-6 col-xl-3">
                                    <div class="device-card">
                                        <div class="device-icon text-primary">
                                            <i class="fas fa-cash-register"></i>
                                        </div>
                                        <h5 class="device-name">Self-Checkout #4</h5>
                                        <div class="device-status mb-2">
                                            <div class="status-indicator status-online"></div>
                                            <span>Online</span>
                                        </div>
                                        <div class="device-metrics">
                                            <div class="d-flex justify-content-between mb-2">
                                                <span>Transactions Today:</span>
                                                <strong>42</strong>
                                            </div>
                                            <div class="d-flex justify-content-between">
                                                <span>Status:</span>
                                                <strong>Available</strong>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="col-md-6 col-xl-3">
                                    <div class="device-card">
                                        <div class="device-icon text-primary">
                                            <i class="fas fa-weight"></i>
                                        </div>
                                        <h5 class="device-name">Smart Shelf (Produce)</h5>
                                        <div class="device-status mb-2">
                                            <div class="status-indicator status-warning"></div>
                                            <span>Warning</span>
                                        </div>
                                        <div class="device-metrics">
                                            <div class="d-flex justify-content-between mb-2">
                                                <span>Stock Level:</span>
                                                <strong class="text-warning">18%</strong>
                                            </div>
                                            <div class="d-flex justify-content-between">
                                                <span>Alert:</span>
                                                <strong>Restock Needed</strong>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="d-flex justify-content-center mt-4">
                                <button class="btn btn-primary">Load More Devices</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Floor Staff Views -->
            <div class="view-container" id="tasks-view">
                <h2 class="mb-4">My Tasks</h2>
                
                <div class="row g-4">
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-primary-soft">
                                    <i class="fas fa-tasks"></i>
                                </div>
                                <h5 class="card-title">Total Tasks</h5>
                            </div>
                            <div class="card-value">12</div>
                            <div class="card-subtitle">
                                For today
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-success-soft">
                                    <i class="fas fa-check-circle"></i>
                                </div>
                                <h5 class="card-title">Completed</h5>
                            </div>
                            <div class="card-value">5</div>
                            <div class="card-subtitle">
                                42% of all tasks
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-warning-soft">
                                    <i class="fas fa-clock"></i>
                                </div>
                                <h5 class="card-title">In Progress</h5>
                            </div>
                            <div class="card-value">2</div>
                            <div class="card-subtitle">
                                17% of all tasks
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-md-6 col-xl-3">
                        <div class="dashboard-card">
                            <div class="card-header">
                                <div class="card-icon bg-danger-soft">
                                    <i class="fas fa-hourglass-end"></i>
                                </div>
                                <h5 class="card-title">Overdue</h5>
                            </div>
                            <div class="card-value">1</div>
                            <div class="card-subtitle">
                                8% of all tasks
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="row mt-4">
                    <div class="col-lg-8">
                        <div class="dashboard-card">
                            <div class="card-header d-flex justify-content-between align-items-center mb-3">
                                <h5 class="card-title mb-0">Today's Tasks</h5>
                                <div class="dropdown">
                                    <button class="btn btn-sm btn-outline-secondary dropdown-toggle" type="button" id="taskSortDropdown" data-bs-toggle="dropdown" aria-expanded="false">
                                        Sort by Priority
                                    </button>
                                    <ul class="dropdown-menu" aria-labelledby="taskSortDropdown">
                                        <li><a class="dropdown-item" href="javascript:void(0)">Sort by Priority</a></li>
                                        <li><a class="dropdown-item" href="javascript:void(0)">Sort by Due Time</a></li>
                                        <li><a class="dropdown-item" href="javascript:void(0)">Sort by Type</a></li>
                                    </ul>
                                </div>
                            </div>
                            
                            <div class="task-list">
                                <div class="task-item">
                                    <div class="task-checkbox">
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" value="" id="task1">
                                            <label class="form-check-label" for="task1"></label>
                                        </div>
                                    </div>
                                    <div class="task-content">
                                        <h6 class="task-title">Restock cereal aisle (Urgent)</h6>
                                        <div class="task-meta">
                                            <span><i class="fas fa-clock me-1"></i> Due: 10:30 AM</span>
                                            <span><i class="fas fa-map-marker-alt me-1"></i> Aisle 7</span>
                                            <span><i class="fas fa-tag me-1"></i> Restocking</span>
                                        </div>
                                    </div>
                                    <div>
                                        <span class="badge bg-danger">High</span>
                                    </div>
                                </div>
                                
                                <div class="task-item">
                                    <div class="task-checkbox">
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" value="" id="task2">
                                            <label class="form-check-label" for="task2"></label>
                                        </div>
                                    </div>
                                    <div class="task-content">
                                        <h6 class="task-title">Clean spill in produce section</h6>
                                        <div class="task-meta">
                                            <span><i class="fas fa-clock me-1"></i> Due: 11:00 AM</span>
                                            <span><i class="fas fa-map-marker-alt me-1"></i> Fresh Produce</span>
                                            <span><i class="fas fa-tag me-1"></i> Cleaning</span>
                                        </div>
                                    </div>
                                    <div>
                                        <span class="badge bg-warning">Medium</span>
                                    </div>
                                </div>
                                
                                <div class="task-item">
                                    <div class="task-checkbox">
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" value="" id="task3" checked>
                                            <label class="form-check-label" for="task3"></label>
                                        </div>
                                    </div>
                                    <div class="task-content">
                                        <h6 class="task-title text-decoration-line-through">Check and update price tags</h6>
                                        <div class="task-meta">
                                            <span><i class="fas fa-clock me-1"></i> Due: 9:30 AM</span>
                                            <span><i class="fas fa-map-marker-alt me-1"></i> Dairy Section</span>
                                            <span><i class="fas fa-tag me-1"></i> Pricing</span>
                                        </div>
                                    </div>
                                    <div>
                                        <span class="badge bg-secondary">Completed</span>
                                    </div>
                                </div>
                                
                                <div class="task-item">
                                    <div class="task-checkbox">
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" value="" id="task4" checked>
                                            <label class="form-check-label" for="task4"></label>
                                        </div>
                                    </div>
                                    <div class="task-content">
                                        <h6 class="task-title text-decoration-line-through">Assist with delivery unloading</h6>
                                        <div class="task-meta">
                                            <span><i class="fas fa-clock me-1"></i> Due: 8:00 AM</span>
                                            <span><i class="fas fa-map-marker-alt me-1"></i> Loading Dock</span>
                                            <span><i class="fas fa-tag me-1"></i> Inventory</span>
                                        </div>
                                    </div>
                                    <div>
                                        <span class="badge bg-secondary">Completed</span>
                                    </div>
                                </div>
                                
                                <div class="task-item">
                                    <div class="task-checkbox">
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" value="" id="task5">
                                            <label class="form-check-label" for="task5"></label>
                                        </div>
                                    </div>
                                    <div class="task-content">
                                        <h6 class="task-title">Organize promotional display</h6>
                                        <div class="task-meta">
                                            <span><i class="fas fa-clock me-1"></i> Due: 2:00 PM</span>
                                            <span><i class="fas fa-map-marker-alt me-1"></i> Front Entrance</span>
                                            <span><i class="fas fa-tag me-1"></i> Marketing</span>
                                        </div>
                                    </div>
                                    <div>
                                        <span class="badge bg-info">Low</span>
                                    </div>
                                </div>
                                
                                <div class="task-item">
                                    <div class="task-checkbox">
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" value="" id="task6" checked>
                                            <label class="form-check-label" for="task6"></label>
                                        </div>
                                    </div>
                                    <div class="task-content">
                                        <h6 class="task-title text-decoration-line-through">Inventory check on electronics</h6>
                                        <div class="task-meta">
                                            <span><i class="fas fa-clock me-1"></i> Due: 10:00 AM</span>
                                            <span><i class="fas fa-map-marker-alt me-1"></i> Electronics Section</span>
                                            <span><i class="fas fa-tag me-1"></i> Inventory</span>
                                        </div>
                                    </div>
                                    <div>
                                        <span class="badge bg-secondary">Completed</span>
                                    </div>
                                </div>
                                
                                <div class="task-item">
                                    <div class="task-checkbox">
                                        <div class="form-check">
                                            <input class="form-check-input" type="checkbox" value="" id="task7">
                                            <label class="form-check-label" for="task7"></label>
                                        </div>
                                    </div>
                                    <div class="task-content">
                                        <h6 class="task-title">Assist customer with furniture delivery</h6>
                                        <div class="task-meta">
                                            <span><i class="fas fa-clock me-1"></i> Due: 3:30 PM</span>
                                            <span><i class="fas fa-map-marker-alt me-1"></i> Customer Service</span>
                                            <span><i class="fas fa-tag me-1"></i> Customer Assistance</span>
                                        </div>
                                    </div>
                                    <div>
                                        <span class="badge bg-warning">Medium</span>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="d-flex justify-content-center mt-4">
                                <button class="btn btn-primary">See All Tasks</button>
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-lg-4">
                        <div class="dashboard-card mb-4">
                            <div class="card-header">
                                <h5 class="card-title">Task Summary</h5>
                            </div>
                            <div class="chart-container">
                                <canvas id="taskChart"></canvas>
                            </div>
                        </div>
                        
                        <div class="dashboard-card">
                            <div class="card-header">
                                <h5 class="card-title">Add Quick Task</h5>
                            </div>
                            <form>
                                <div class="mb-3">
                                    <label for="quickTaskTitle" class="form-label">Task Title</label>
                                    <input type="text" class="form-control" id="quickTaskTitle" placeholder="Enter task title">
                                </div>
                                <div class="mb-3">
                                    <label for="quickTaskLocation" class="form-label">Location</label>
                                    <select class="form-select" id="quickTaskLocation">
                                        <option>Select location</option>
                                        <option>Fresh Produce</option>
                                        <option>Dairy Section</option>
                                        <option>Bakery</option>
                                        <option>Electronics</option>
                                        <option>Customer Service</option>
                                        <option>Warehouse</option>
                                    </select>
                                </div>
                                <div class="mb-3">
                                    <label for="quickTaskPriority" class="form-label">Priority</label>
                                    <select class="form-select" id="quickTaskPriority">
                                        <option value="low">Low</option>
                                        <option value="medium">Medium</option>
                                        <option value="high">High</option>
                                    </select>
                                </div>
                                <button type="submit" class="btn btn-primary w-100">Add Task</button>
                            </form>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="view-container" id="pos-view">
                <h2 class="mb-4">Point of Sale</h2>
                
                <div class="barcode-scanner">
                    <h5 class="mb-3">Scan Product</h5>
                    <div class="scanner-input mb-3">
                        <i class="fas fa-barcode"></i>
                        <input type="text" class="form-control" id="barcode-input" placeholder="Scan barcode or enter manually">
                    </div>
                    <div class="d-flex gap-2">
                        <button class="btn btn-primary">
                            <i class="fas fa-camera me-2"></i> Camera Scan
                        </button>
                        <button class="btn btn-outline-primary">
                            <i class="fas fa-search me-2"></i> Product Lookup
                        </button>
                    </div>
                </div>
                
                <div class="pos-container">
                    <div class="pos-products">
                        <div class="mb-4">
                            <div class="input-group">
                                <span class="input-group-text"><i class="fas fa-search"></i></span>
                                <input type="text" class="form-control" placeholder="Search products...">
                                <button class="btn btn-outline-secondary dropdown-toggle" type="button" data-bs-toggle="dropdown">Categories</button>
                                <ul class="dropdown-menu dropdown-menu-end">
                                    <li><a class="dropdown-item" href="javascript:void(0)">All Categories</a></li>
                                    <li><a class="dropdown-item" href="javascript:void(0)">Fresh Produce</a></li>
                                    <li><a class="dropdown-item" href="javascript:void(0)">Dairy & Eggs</a></li>
                                    <li><a class="dropdown-item" href="javascript:void(0)">Bakery</a></li>
                                    <li><a class="dropdown-item" href="javascript:void(0)">Beverages</a></li>
                                    <li><a class="dropdown-item" href="javascript:void(0)">Snacks</a></li>
                                </ul>
                            </div>
                        </div>
                        
                        <div class="row g-4">
                            <div class="col-md-6 col-xl-4">
                                <div class="product-card">
                                    <div class="product-image" style="background-image: url('https://cdn.pixabay.com/photo/2016/03/05/19/02/bananas-1238250_1280.jpg')"></div>
                                    <div class="product-info">
                                        <div class="product-category">Fresh Produce</div>
                                        <h5 class="product-title">Organic Bananas</h5>
                                        <div class="product-price">$2.99/bunch</div>
                                        <div class="product-actions">
                                            <button class="btn btn-sm btn-outline-secondary">Details</button>
                                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                                        </div>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="col-md-6 col-xl-4">
                                <div class="product-card">
                                    <div class="product-image" style="background-image: url('https://cdn.pixabay.com/photo/2017/07/05/15/41/milk-2474993_1280.jpg')"></div>
                                    <div class="product-info">
                                        <div class="product-category">Dairy</div>
                                        <h5 class="product-title">Whole Milk</h5>
                                        <div class="product-price">$3.49/gallon</div>
                                        <div class="product-actions">
                                            <button class="btn btn-sm btn-outline-secondary">Details</button>
                                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                                        </div>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="col-md-6 col-xl-4">
                                <div class="product-card">
                                    <div class="product-image" style="background-image: url('https://cdn.pixabay.com/photo/2016/06/30/18/49/bread-1489576_1280.jpg')"></div>
                                    <div class="product-info">
                                        <div class="product-category">Bakery</div>
                                        <h5 class="product-title">Sourdough Bread</h5>
                                        <div class="product-price">$4.99/loaf</div>
                                        <div class="product-actions">
                                            <button class="btn btn-sm btn-outline-secondary">Details</button>
                                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                                        </div>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="col-md-6 col-xl-4">
                                <div class="product-card">
                                    <div class="product-image" style="background-image: url('https://cdn.pixabay.com/photo/2015/09/09/20/17/coffee-933032_1280.jpg')"></div>
                                    <div class="product-info">
                                        <div class="product-category">Beverages</div>
                                        <h5 class="product-title">Premium Coffee</h5>
                                        <div class="product-price">$12.99/bag</div>
                                        <div class="product-actions">
                                            <button class="btn btn-sm btn-outline-secondary">Details</button>
                                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                                        </div>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="col-md-6 col-xl-4">
                                <div class="product-card">
                                    <div class="product-image" style="background-image: url('https://cdn.pixabay.com/photo/2014/08/26/15/28/jam-428094_1280.jpg')"></div>
                                    <div class="product-info">
                                        <div class="product-category">Pantry</div>
                                        <h5 class="product-title">Strawberry Jam</h5>
                                        <div class="product-price">$4.29/jar</div>
                                        <div class="product-actions">
                                            <button class="btn btn-sm btn-outline-secondary">Details</button>
                                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                                        </div>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="col-md-6 col-xl-4">
                                <div class="product-card">
                                    <div class="product-image" style="background-image: url('https://cdn.pixabay.com/photo/2016/06/03/17/33/soap-1433279_1280.jpg')"></div>
                                    <div class="product-info">
                                        <div class="product-category">Household</div>
                                        <h5 class="product-title">Natural Hand Soap</h5>
                                        <div class="product-price">$3.99/bottle</div>
                                        <div class="product-actions">
                                            <button class="btn btn-sm btn-outline-secondary">Details</button>
                                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="pos-cart">
                        <div class="pos-cart-header">
                            <h5 class="mb-2">Current Sale</h5>
                            <div class="d-flex gap-2 mb-3">
                                <span class="badge bg-primary">Sale #INV-7851</span>
                                <span class="badge bg-secondary">Items: 3</span>
                            </div>
                            <div class="input-group mb-3">
                                <span class="input-group-text"><i class="fas fa-user"></i></span>
                                <input type="text" class="form-control" placeholder="Customer Phone / Loyalty ID">
                                <button class="btn btn-outline-secondary">Find</button>
                            </div>
                        </div>
                        
                        <div class="pos-cart-items">
                            <div class="pos-cart-item">
                                <div class="pos-item-info">
                                    <div class="pos-item-title">Organic Bananas</div>
                                    <div class="pos-item-price">$2.99/bunch</div>
                                </div>
                                <div class="pos-item-quantity">
                                    <button class="pos-quantity-btn">-</button>
                                    <span>2</span>
                                    <button class="pos-quantity-btn">+</button>
                                </div>
                                <div class="pos-item-total fw-bold">
                                    $5.98
                                </div>
                                <button class="btn btn-sm text-danger">
                                    <i class="fas fa-times"></i>
                                </button>
                            </div>
                            
                            <div class="pos-cart-item">
                                <div class="pos-item-info">
                                    <div class="pos-item-title">Whole Milk</div>
                                    <div class="pos-item-price">$3.49/gallon</div>
                                </div>
                                <div class="pos-item-quantity">
                                    <button class="pos-quantity-btn">-</button>
                                    <span>1</span>
                                    <button class="pos-quantity-btn">+</button>
                                </div>
                                <div class="pos-item-total fw-bold">
                                    $3.49
                                </div>
                                <button class="btn btn-sm text-danger">
                                    <i class="fas fa-times"></i>
                                </button>
                            </div>
                            
                            <div class="pos-cart-item">
                                <div class="pos-item-info">
                                    <div class="pos-item-title">Strawberry Jam</div>
                                    <div class="pos-item-price">$4.29/jar</div>
                                </div>
                                <div class="pos-item-quantity">
                                    <button class="pos-quantity-btn">-</button>
                                    <span>1</span>
                                    <button class="pos-quantity-btn">+</button>
                                </div>
                                <div class="pos-item-total fw-bold">
                                    $4.29
                                </div>
                                <button class="btn btn-sm text-danger">
                                    <i class="fas fa-times"></i>
                                </button>
                            </div>
                        </div>
                        
                        <div class="pos-cart-total">
                            <div class="pos-total-row">
                                <span>Subtotal</span>
                                <span>$13.76</span>
                            </div>
                            <div class="pos-total-row">
                                <span>Tax (8%)</span>
                                <span>$1.10</span>
                            </div>
                            <div class="pos-total-row">
                                <span>Discount</span>
                                <span>-$0.00</span>
                            </div>
                            <div class="pos-total-row pos-grand-total">
                                <span>TOTAL</span>
                                <span>$14.86</span>
                            </div>
                            
                            <div class="mt-4">
                                <div class="d-grid gap-2">
                                    <button class="btn btn-outline-secondary">
                                        <i class="fas fa-percent me-2"></i> Apply Discount
                                    </button>
                                    <button class="btn btn-outline-secondary">
                                        <i class="fas fa-trash me-2"></i> Clear Sale
                                    </button>
                                    <button class="btn btn-primary btn-lg">
                                        <i class="fas fa-credit-card me-2"></i> Proceed to Payment
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Customer Views -->
            <div class="view-container" id="product-catalog-view">
                <div class="d-flex justify-content-between align-items-center flex-wrap mb-4">
                    <h2>Product Catalog</h2>
                    <div class="d-flex gap-2">
                        <div class="input-group" style="width: 300px;">
                            <input type="text" class="form-control" placeholder="Search products...">
                            <button class="btn btn-primary" type="button">
                                <i class="fas fa-search"></i>
                            </button>
                        </div>
                    </div>
                </div>
                
                <div class="row g-4">
                    <div class="col-lg-9">
                        <div class="dashboard-card mb-4">
                            <div class="d-flex justify-content-between align-items-center flex-wrap mb-4">
                                <div class="d-flex gap-2 flex-wrap">
                                    <button class="btn btn-primary">All Products</button>
                                    <button class="btn btn-outline-secondary">Fresh Produce</button>
                                    <button class="btn btn-outline-secondary">Dairy & Eggs</button>
                                    <button class="btn btn-outline-secondary">Bakery</button>
                                    <button class="btn btn-outline-secondary">Electronics</button>
                                    <button class="btn btn-outline-secondary">Home & Kitchen</button>
                                </div>
                                <div class="d-flex align-items-center gap-2">
                                    <span>Sort by:</span>
                                    <select class="form-select form-select-sm" style="width: 150px;">
                                        <option>Popularity</option>
                                        <option>Price: Low to High</option>
                                        <option>Price: High to Low</option>
                                        <option>Rating</option>
                                        <option>New Arrivals</option>
                                    </select>
                                </div>
                            </div>
                            
                            <div class="product-grid">
                                <div class="product-card">
                                    <div class="product-image" style="background-image: url('https://cdn.pixabay.com/photo/2016/03/05/19/02/bananas-1238250_1280.jpg')"></div>
                                    <div class="product-info">
                                        <div class="product-category">Fresh Produce</div>
                                        <h5 class="product-title">Organic Bananas</h5>
                                        <div class="product-price">$2.99/bunch</div>
                                        <div class="d-flex align-items-center gap-1 mb-2">
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star-half-alt text-warning"></i>
                                            <span class="ms-1">(42)</span>
                                        </div>
                                        <div class="product-actions">
                                            <button class="btn btn-sm btn-outline-secondary">
                                                <i class="fas fa-heart"></i>
                                            </button>
                                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="product-card">
                                    <div class="product-image" style="background-image: url('https://cdn.pixabay.com/photo/2017/07/05/15/41/milk-2474993_1280.jpg')"></div>
                                    <div class="product-info">
                                        <div class="product-category">Dairy</div>
                                        <h5 class="product-title">Whole Milk</h5>
                                        <div class="product-price">$3.49/gallon</div>
                                        <div class="d-flex align-items-center gap-1 mb-2">
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="far fa-star text-warning"></i>
                                            <span class="ms-1">(28)</span>
                                        </div>
                                        <div class="product-actions">
                                            <button class="btn btn-sm btn-outline-secondary">
                                                <i class="fas fa-heart"></i>
                                            </button>
                                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="product-card">
                                    <div class="product-image" style="background-image: url('https://cdn.pixabay.com/photo/2016/06/30/18/49/bread-1489576_1280.jpg')"></div>
                                    <div class="product-info">
                                        <div class="product-category">Bakery</div>
                                        <h5 class="product-title">Sourdough Bread</h5>
                                        <div class="product-price">$4.99/loaf</div>
                                        <div class="d-flex align-items-center gap-1 mb-2">
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <span class="ms-1">(56)</span>
                                        </div>
                                        <div class="product-actions">
                                            <button class="btn btn-sm btn-outline-secondary">
                                                <i class="fas fa-heart"></i>
                                            </button>
                                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="product-card">
                                    <div class="product-image" style="background-image: url('https://cdn.pixabay.com/photo/2015/09/09/20/17/coffee-933032_1280.jpg')"></div>
                                    <div class="product-info">
                                        <div class="product-category">Beverages</div>
                                        <h5 class="product-title">Premium Coffee</h5>
                                        <div class="product-price">$12.99/bag</div>
                                        <div class="d-flex align-items-center gap-1 mb-2">
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star-half-alt text-warning"></i>
                                            <span class="ms-1">(37)</span>
                                        </div>
                                        <div class="product-actions">
                                            <button class="btn btn-sm btn-outline-secondary">
                                                <i class="fas fa-heart"></i>
                                            </button>
                                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="product-card">
                                    <div class="product-image" style="background-image: url('https://cdn.pixabay.com/photo/2014/08/26/15/28/jam-428094_1280.jpg')"></div>
                                    <div class="product-info">
                                        <div class="product-category">Pantry</div>
                                        <h5 class="product-title">Strawberry Jam</h5>
                                        <div class="product-price">$4.29/jar</div>
                                        <div class="d-flex align-items-center gap-1 mb-2">
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star-half-alt text-warning"></i>
                                            <i class="far fa-star text-warning"></i>
                                            <span class="ms-1">(19)</span>
                                        </div>
                                        <div class="product-actions">
                                            <button class="btn btn-sm btn-outline-secondary">
                                                <i class="fas fa-heart"></i>
                                            </button>
                                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="product-card">
                                    <div class="product-image" style="background-image: url('https://cdn.pixabay.com/photo/2016/11/19/15/50/business-1839876_1280.jpg')"></div>
                                    <div class="product-info">
                                        <div class="product-category">Electronics</div>
                                        <h5 class="product-title">Wireless Earbuds</h5>
                                        <div class="product-price">$89.99</div>
                                        <div class="d-flex align-items-center gap-1 mb-2">
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="far fa-star text-warning"></i>
                                            <span class="ms-1">(64)</span>
                                        </div>
                                        <div class="product-actions">
                                            <button class="btn btn-sm btn-outline-secondary">
                                                <i class="fas fa-heart"></i>
                                            </button>
                                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="product-card">
                                    <div class="product-image" style="background-image: url('https://cdn.pixabay.com/photo/2016/11/18/17/20/flowers-1835619_1280.jpg')"></div>
                                    <div class="product-info">
                                        <div class="product-category">Home & Living</div>
                                        <h5 class="product-title">Decorative Vase</h5>
                                        <div class="product-price">$24.99</div>
                                        <div class="d-flex align-items-center gap-1 mb-2">
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="far fa-star text-warning"></i>
                                            <span class="ms-1">(32)</span>
                                        </div>
                                        <div class="product-actions">
                                            <button class="btn btn-sm btn-outline-secondary">
                                                <i class="fas fa-heart"></i>
                                            </button>
                                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="product-card">
                                    <div class="product-image" style="background-image: url('https://cdn.pixabay.com/photo/2015/05/04/10/16/vegetables-752153_1280.jpg')"></div>
                                    <div class="product-info">
                                        <div class="product-category">Fresh Produce</div>
                                        <h5 class="product-title">Mixed Vegetables Pack</h5>
                                        <div class="product-price">$7.49/pack</div>
                                        <div class="d-flex align-items-center gap-1 mb-2">
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star-half-alt text-warning"></i>
                                            <span class="ms-1">(48)</span>
                                        </div>
                                        <div class="product-actions">
                                            <button class="btn btn-sm btn-outline-secondary">
                                                <i class="fas fa-heart"></i>
                                            </button>
                                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="product-card">
                                    <div class="product-image" style="background-image: url('https://cdn.pixabay.com/photo/2016/06/03/17/33/soap-1433279_1280.jpg')"></div>
                                    <div class="product-info">
                                        <div class="product-category">Health & Beauty</div>
                                        <h5 class="product-title">Natural Hand Soap</h5>
                                        <div class="product-price">$3.99/bottle</div>
                                        <div class="d-flex align-items-center gap-1 mb-2">
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <i class="fas fa-star text-warning"></i>
                                            <span class="ms-1">(72)</span>
                                        </div>
                                        <div class="product-actions">
                                            <button class="btn btn-sm btn-outline-secondary">
                                                <i class="fas fa-heart"></i>
                                            </button>
                                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                                        </div>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="d-flex justify-content-center mt-4">
                                <nav aria-label="Product pagination">
                                    <ul class="pagination">
                                        <li class="page-item disabled">
                                            <a class="page-link" href="javascript:void(0)" tabindex="-1" aria-disabled="true">Previous</a>
                                        </li>
                                        <li class="page-item active"><a class="page-link" href="javascript:void(0)">1</a></li>
                                        <li class="page-item"><a class="page-link" href="javascript:void(0)">2</a></li>
                                        <li class="page-item"><a class="page-link" href="javascript:void(0)">3</a></li>
                                        <li class="page-item">
                                            <a class="page-link" href="javascript:void(0)">Next</a>
                                        </li>
                                    </ul>
                                </nav>
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-lg-3">
                        <div class="loyalty-widget">
                            <div class="loyalty-pattern"></div>
                            <div class="loyalty-header">
                                <h6 class="mb-0">Nexus Rewards</h6>
                                <i class="fas fa-gem"></i>
                            </div>
                            <div class="loyalty-points">2,450</div>
                            <div>Available Points</div>
                            <div class="progress mt-3" style="height: 10px;">
                                <div class="progress-bar bg-warning" role="progressbar" style="width: 70%" aria-valuenow="70" aria-valuemin="0" aria-valuemax="100"></div>
                            </div>
                            <div class="d-flex justify-content-between mt-2 small">
                                <span>Current Tier: Gold</span>
                                <span>Next: Platinum</span>
                            </div>
                            <button class="btn btn-light btn-sm mt-3 w-100">View Rewards</button>
                        </div>
                        
                        <div class="shopping-cart-widget">
                            <div class="d-flex justify-content-between align-items-center mb-4">
                                <h5 class="mb-0">Your Cart</h5>
                                <span class="badge bg-primary">3 Items</span>
                            </div>
                            
                            <div class="cart-item">
                                <div class="cart-item-image" style="background-image: url('https://cdn.pixabay.com/photo/2016/03/05/19/02/bananas-1238250_1280.jpg')"></div>
                                <div class="cart-item-details">
                                    <div class="cart-item-name">Organic Bananas</div>
                                    <div class="cart-item-price">$2.99</div>
                                </div>
                                <input type="number" class="form-control form-control-sm cart-item-quantity" value="2" min="1">
                                <div class="cart-item-remove">
                                    <i class="fas fa-trash"></i>
                                </div>
                            </div>
                            
                            <div class="cart-item">
                                <div class="cart-item-image" style="background-image: url('https://cdn.pixabay.com/photo/2017/07/05/15/41/milk-2474993_1280.jpg')"></div>
                                <div class="cart-item-details">
                                    <div class="cart-item-name">Whole Milk</div>
                                    <div class="cart-item-price">$3.49</div>
                                </div>
                                <input type="number" class="form-control form-control-sm cart-item-quantity" value="1" min="1">
                                <div class="cart-item-remove">
                                    <i class="fas fa-trash"></i>
                                </div>
                            </div>
                            
                            <div class="cart-item">
                                <div class="cart-item-image" style="background-image: url('https://cdn.pixabay.com/photo/2014/08/26/15/28/jam-428094_1280.jpg')"></div>
                                <div class="cart-item-details">
                                    <div class="cart-item-name">Strawberry Jam</div>
                                    <div class="cart-item-price">$4.29</div>
                                </div>
                                <input type="number" class="form-control form-control-sm cart-item-quantity" value="1" min="1">
                                <div class="cart-item-remove">
                                    <i class="fas fa-trash"></i>
                                </div>
                            </div>
                            
                            <div class="pos-cart-total mt-3">
                                <div class="pos-total-row">
                                    <span>Subtotal</span>
                                    <span>$13.76</span>
                                </div>
                                <div class="pos-total-row">
                                    <span>Tax (8%)</span>
                                    <span>$1.10</span>
                                </div>
                                <div class="pos-total-row">
                                    <span>Shipping</span>
                                    <span>$0.00</span>
                                </div>
                                <div class="pos-total-row pos-grand-total">
                                    <span>TOTAL</span>
                                    <span>$14.86</span>
                                </div>
                                
                                <div class="mt-4">
                                    <div class="d-grid">
                                        <button class="btn btn-primary">
                                            <i class="fas fa-shopping-cart me-2"></i> Checkout
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="view-container" id="loyalty-rewards-view">
                <h2 class="mb-4">Your Loyalty Rewards</h2>
                
                <div class="row g-4">
                    <div class="col-lg-8">
                        <div class="dashboard-card mb-4">
                            <div class="row g-0">
                                <div class="col-md-8">
                                    <div class="p-4">
                                        <h5 class="mb-2">Welcome to Nexus Rewards!</h5>
                                        <p>Earn points with every purchase and unlock exclusive benefits.</p>
                                        <div class="d-flex align-items-center mb-3">
                                            <div style="width: 35px; height: 35px; border-radius: 50%; background-color: #f1c40f; display: flex; align-items: center; justify-content: center; margin-right: 15px;">
                                                <i class="fas fa-crown text-white"></i>
                                            </div>
                                            <div>
                                                <strong>Gold Member</strong>
                                                <div class="small text-muted">Since October 2024</div>
                                            </div>
                                        </div>
                                        
                                        <div class="progress mb-2" style="height: 12px;">
                                            <div class="progress-bar bg-warning" role="progressbar" style="width: 70%" aria-valuenow="70" aria-valuemin="0" aria-valuemax="100"></div>
                                        </div>
                                        <div class="d-flex justify-content-between mb-4">
                                            <small>2,450 points</small>
                                            <small>3,500 points needed for Platinum</small>
                                        </div>
                                        
                                        <div class="d-flex gap-2">
                                            <button class="btn btn-primary">
                                                <i class="fas fa-gift me-2"></i> Redeem Points
                                            </button>
                                            <button class="btn btn-outline-primary">
                                                <i class="fas fa-history me-2"></i> Points History
                                            </button>
                                        </div>
                                    </div>
                                </div>
                                <div class="col-md-4 d-none d-md-block" style="background: linear-gradient(135deg, #3498db 0%, #2c3e50 100%); display: flex; align-items: center; justify-content: center; color: white; border-radius: 0 12px 12px 0;">
                                    <div class="p-4 text-center">
                                        <i class="fas fa-gem fa-3x mb-3"></i>
                                        <h3 class="mb-2">2,450</h3>
                                        <p class="mb-0">Available Points</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                        
                        <div class="dashboard-card">
                            <div class="card-header d-flex justify-content-between align-items-center mb-4">
                                <h5 class="card-title mb-0">Available Rewards</h5>
                                <div class="btn-group">
                                    <button class="btn btn-sm btn-outline-primary active">All Rewards</button>
                                    <button class="btn btn-sm btn-outline-primary">For You</button>
                                    <button class="btn btn-sm btn-outline-primary">New</button>
                                </div>
                            </div>
                            
                            <div class="row g-4">
                                <div class="col-md-6">
                                    <div class="dashboard-card">
                                        <div class="d-flex justify-content-between align-items-center mb-3">
                                            <span class="badge bg-primary">500 Points</span>
                                            <span class="badge bg-secondary">Expires in 30 days</span>
                                        </div>
                                        <h5>$10 Off Your Next Purchase</h5>
                                        <p class="text-muted mb-4">Redeem your points for an instant $10 discount on any purchase over $50.</p>
                                        <button class="btn btn-sm btn-primary">Redeem Now</button>
                                    </div>
                                </div>
                                
                                <div class="col-md-6">
                                    <div class="dashboard-card">
                                        <div class="d-flex justify-content-between align-items-center mb-3">
                                            <span class="badge bg-primary">750 Points</span>
                                            <span class="badge bg-secondary">Expires in 30 days</span>
                                        </div>
                                        <h5>Free Delivery</h5>
                                        <p class="text-muted mb-4">Get free delivery on your next online order with no minimum purchase required.</p>
                                        <button class="btn btn-sm btn-primary">Redeem Now</button>
                                    </div>
                                </div>
                                
                                <div class="col-md-6">
                                    <div class="dashboard-card">
                                        <div class="d-flex justify-content-between align-items-center mb-3">
                                            <span class="badge bg-primary">1,000 Points</span>
                                            <span class="badge bg-secondary">Expires in 30 days</span>
                                        </div>
                                        <h5>Exclusive Product Bundle</h5>
                                        <p class="text-muted mb-4">Redeem for our premium gourmet food selection bundle valued at $25.</p>
                                        <button class="btn btn-sm btn-primary">Redeem Now</button>
                                    </div>
                                </div>
                                
                                <div class="col-md-6">
                                    <div class="dashboard-card">
                                        <div class="d-flex justify-content-between align-items-center mb-3">
                                            <span class="badge bg-primary">1,500 Points</span>
                                            <span class="badge bg-secondary">Expires in 60 days</span>
                                        </div>
                                        <h5>Personal Shopping Assistant</h5>
                                        <p class="text-muted mb-4">Enjoy a 30-minute session with our personal shopper for a customized shopping experience.</p>
                                        <button class="btn btn-sm btn-primary">Redeem Now</button>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="col-lg-4">
                        <div class="dashboard-card mb-4">
                            <h5 class="mb-4">Membership Tiers</h5>
                            
                            <div class="card mb-3">
                                <div class="card-body">
                                    <div class="d-flex align-items-center">
                                        <div style="width: 40px; height: 40px; border-radius: 50%; background-color: #95a5a6; display: flex; align-items: center; justify-content: center; margin-right: 15px;">
                                            <i class="fas fa-medal text-white"></i>
                                        </div>
                                        <div>
                                            <h6 class="mb-1">Silver</h6>
                                            <p class="mb-0 small">0 - 1,000 points</p>
                                        </div>
                                    </div>
                                    <div class="mt-2 ps-5">
                                        <ul class="small text-muted mb-0 ps-3">
                                            <li>Earn 1 point per $1 spent</li>
                                            <li>Birthday surprise</li>
                                            <li>Exclusive newsletter</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="card mb-3 border-warning">
                                <div class="card-body">
                                    <div class="d-flex align-items-center">
                                        <div style="width: 40px; height: 40px; border-radius: 50%; background-color: #f1c40f; display: flex; align-items: center; justify-content: center; margin-right: 15px;">
                                            <i class="fas fa-crown text-white"></i>
                                        </div>
                                        <div>
                                            <h6 class="mb-1">Gold <span class="badge bg-warning text-dark ms-2">Current</span></h6>
                                            <p class="mb-0 small">1,000 - 3,500 points</p>
                                        </div>
                                    </div>
                                    <div class="mt-2 ps-5">
                                        <ul class="small text-muted mb-0 ps-3">
                                            <li>All Silver benefits</li>
                                            <li>Earn 1.5 points per $1 spent</li>
                                            <li>Early access to sales</li>
                                            <li>Exclusive Gold member discounts</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="card mb-3">
                                <div class="card-body">
                                    <div class="d-flex align-items-center">
                                        <div style="width: 40px; height: 40px; border-radius: 50%; background-color: #7f8c8d; display: flex; align-items: center; justify-content: center; margin-right: 15px;">
                                            <i class="fas fa-gem text-white"></i>
                                        </div>
                                        <div>
                                            <h6 class="mb-1">Platinum</h6>
                                            <p class="mb-0 small">3,500+ points</p>
                                        </div>
                                    </div>
                                    <div class="mt-2 ps-5">
                                        <ul class="small text-muted mb-0 ps-3">
                                            <li>All Gold benefits</li>
                                            <li>Earn 2 points per $1 spent</li>
                                            <li>Dedicated customer service line</li>
                                            <li>Exclusive events and tastings</li>
                                            <li>Free delivery on all orders</li>
                                        </ul>
                                    </div>
                                </div>
                            </div>
                        </div>
                        
                        <div class="dashboard-card">
                            <h5 class="mb-3">Recent Activity</h5>
                            <div class="list-group list-group-flush">
                                <div class="list-group-item px-0">
                                    <div class="d-flex justify-content-between align-items-center">
                                        <div>
                                            <h6 class="mb-1">Purchase</h6>
                                            <p class="text-muted small mb-0">Order #INV-7842</p>
                                        </div>
                                        <div class="text-end">
                                            <h6 class="text-success mb-1">+125 points</h6>
                                            <p class="text-muted small mb-0">May 15, 2025</p>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="list-group-item px-0">
                                    <div class="d-flex justify-content-between align-items-center">
                                        <div>
                                            <h6 class="mb-1">Redeemed</h6>
                                            <p class="text-muted small mb-0">$10 Off Coupon</p>
                                        </div>
                                        <div class="text-end">
                                            <h6 class="text-danger mb-1">-500 points</h6>
                                            <p class="text-muted small mb-0">May 10, 2025</p>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="list-group-item px-0">
                                    <div class="d-flex justify-content-between align-items-center">
                                        <div>
                                            <h6 class="mb-1">Purchase</h6>
                                            <p class="text-muted small mb-0">Order #INV-7836</p>
                                        </div>
                                        <div class="text-end">
                                            <h6 class="text-success mb-1">+78 points</h6>
                                            <p class="text-muted small mb-0">May 5, 2025</p>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="list-group-item px-0">
                                    <div class="d-flex justify-content-between align-items-center">
                                        <div>
                                            <h6 class="mb-1">Purchase</h6>
                                            <p class="text-muted small mb-0">Order #INV-7824</p>
                                        </div>
                                        <div class="text-end">
                                            <h6 class="text-success mb-1">+145 points</h6>
                                            <p class="text-muted small mb-0">Apr 28, 2025</p>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Modals -->
    <div class="modal-backdrop" id="productModal">
        <div class="custom-modal">
            <div class="modal-header">
                <h5 class="modal-title">Product Details</h5>
                <button class="modal-close" id="closeProductModal">×</button>
            </div>
            <div class="modal-body">
                <div class="row">
                    <div class="col-md-5">
                        <img src="https://cdn.pixabay.com/photo/2016/03/05/19/02/bananas-1238250_1280.jpg" alt="Organic Bananas" class="img-fluid rounded">
                    </div>
                    <div class="col-md-7">
                        <h4>Organic Bananas</h4>
                        <div class="d-flex align-items-center gap-1 mb-2">
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star text-warning"></i>
                            <i class="fas fa-star-half-alt text-warning"></i>
                            <span class="ms-1">(42 reviews)</span>
                        </div>
                        <h5 class="mb-3">$2.99/bunch</h5>
                        <p>Our organic bananas are sourced from sustainable farms. Each bunch contains 5-7 bananas at the perfect ripeness for your enjoyment.</p>
                        <div class="mb-3">
                            <strong>Origin:</strong> Ecuador<br>
                            <strong>Category:</strong> Fresh Produce<br>
                            <strong>SKU:</strong> FP-1234<br>
                            <strong>Availability:</strong> <span class="text-success">In Stock</span>
                        </div>
                        <div class="d-flex align-items-center mb-3">
                            <div class="input-group me-3" style="width: 120px;">
                                <button class="btn btn-outline-secondary" type="button">-</button>
                                <input type="text" class="form-control text-center" value="1">
                                <button class="btn btn-outline-secondary" type="button">+</button>
                            </div>
                            <button class="btn btn-primary">
                                <i class="fas fa-cart-plus me-2"></i> Add to Cart
                            </button>
                        </div>
                    </div>
                </div>
                
                <div class="mt-4">
                    <h5>Product Description</h5>
                    <p>These premium organic bananas are a perfect healthy snack, rich in potassium and fiber. They are harvested at the perfect stage of ripeness to ensure optimal flavor and nutrition.</p>
                    <p>Our bananas are certified organic, meaning they are grown without synthetic pesticides or fertilizers. They are harvested ethically, ensuring fair working conditions for all farmers involved in the growing process.</p>
                    
                    <h5 class="mt-4">Nutrition Facts</h5>
                    <table class="table table-sm">
                        <tbody>
                            <tr>
                                <th>Calories</th>
                                <td>105 kcal</td>
                            </tr>
                            <tr>
                                <th>Total Fat</th>
                                <td>0.4g</td>
                            </tr>
                            <tr>
                                <th>Sodium</th>
                                <td>1mg</td>
                            </tr>
                            <tr>
                                <th>Total Carbohydrate</th>
                                <td>27g</td>
                            </tr>
                            <tr>
                                <th>Dietary Fiber</th>
                                <td>3.1g</td>
                            </tr>
                            <tr>
                                <th>Sugars</th>
                                <td>14g</td>
                            </tr>
                            <tr>
                                <th>Protein</th>
                                <td>1.3g</td>
                            </tr>
                            <tr>
                                <th>Potassium</th>
                                <td>422mg</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
            <div class="modal-footer">
                <button class="btn btn-secondary" id="closeProductModalBtn">Close</button>
                <button class="btn btn-primary">Add to Cart</button>
            </div>
        </div>
    </div>
    
    <!-- Payment Modal -->
    <div class="modal-backdrop" id="paymentModal">
        <div class="custom-modal">
            <div class="modal-header">
                <h5 class="modal-title">Complete Payment</h5>
                <button class="modal-close" id="closePaymentModal">×</button>
            </div>
            <div class="modal-body">
                <div class="mb-4">
                    <h6>Order Summary</h6>
                    <div class="d-flex justify-content-between mb-2">
                        <span>Subtotal (3 items)</span>
                        <span>$13.76</span>
                    </div>
                    <div class="d-flex justify-content-between mb-2">
                        <span>Tax (8%)</span>
                        <span>$1.10</span>
                    </div>
                    <div class="d-flex justify-content-between mb-2">
                        <span>Discount</span>
                        <span>-$0.00</span>
                    </div>
                    <div class="d-flex justify-content-between fw-bold">
                        <span>Total</span>
                        <span>$14.86</span>
                    </div>
                </div>
                
                <div class="mb-4">
                    <h6>Payment Method</h6>
                    <div class="btn-group w-100 mb-3">
                        <input type="radio" class="btn-check" name="paymentType" id="payCard" autocomplete="off" checked>
                        <label class="btn btn-outline-primary" for="payCard">
                            <i class="fas fa-credit-card me-2"></i> Card
                        </label>
                        
                        <input type="radio" class="btn-check" name="paymentType" id="payCash" autocomplete="off">
                        <label class="btn btn-outline-primary" for="payCash">
                            <i class="fas fa-money-bill-wave me-2"></i> Cash
                        </label>
                        
                        <input type="radio" class="btn-check" name="paymentType" id="payDigital" autocomplete="off">
                        <label class="btn btn-outline-primary" for="payDigital">
                            <i class="fas fa-mobile-alt me-2"></i> Digital Wallet
                        </label>
                    </div>
                    
                    <div id="cardPaymentForm">
                        <div class="mb-3">
                            <label for="cardNumber" class="form-label">Card Number</label>
                            <div class="input-group">
                                <span class="input-group-text"><i class="fas fa-credit-card"></i></span>
                                <input type="text" class="form-control" id="cardNumber" placeholder="1234 5678 9012 3456">
                            </div>
                        </div>
                        <div class="row">
                            <div class="col-md-6 mb-3">
                                <label for="expiryDate" class="form-label">Expiry Date</label>
                                <input type="text" class="form-control" id="expiryDate" placeholder="MM/YY">
                            </div>
                            <div class="col-md-6 mb-3">
                                <label for="cvv" class="form-label">CVV</label>
                                <input type="text" class="form-control" id="cvv" placeholder="123">
                            </div>
                        </div>
                        <div class="mb-3">
                            <label for="cardName" class="form-label">Name on Card</label>
                            <input type="text" class="form-control" id="cardName" placeholder="John Doe">
                        </div>
                    </div>
                </div>
                
                <div class="mb-3">
                    <div class="form-check">
                        <input class="form-check-input" type="checkbox" id="savePaymentInfo">
                        <label class="form-check-label" for="savePaymentInfo">
                            Save payment information for future purchases
                        </label>
                    </div>
                </div>
                
                <div class="alert alert-info d-flex align-items-center" role="alert">
                    <i class="fas fa-info-circle me-2"></i>
                    <div>Your payment information is encrypted and secure.</div>
                </div>
            </div>
            <div class="modal-footer">
                <button class="btn btn-secondary" id="closePaymentModalBtn">Cancel</button>
                <button class="btn btn-primary">
                    <i class="fas fa-lock me-2"></i> Pay $14.86
                </button>
            </div>
        </div>
    </div>
    
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.0.0/dist/chart.umd.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/apexcharts@3.41.0/dist/apexcharts.min.js"></script>
    <script id="app-script">
        // DOM Elements
        const sidebar = document.getElementById('sidebar');
        const sidebarToggle = document.getElementById('sidebar-toggle');
        const mainContent = document.getElementById('main-content');
        const roleSelect = document.getElementById('role-select');
        const currentRole = document.getElementById('current-role');
        
        // Navigation Links
        const navLinks = document.querySelectorAll('.nav-link');
        
        // Modals
        const productModal = document.getElementById('productModal');
        const closeProductModal = document.getElementById('closeProductModal');
        const closeProductModalBtn = document.getElementById('closeProductModalBtn');
        
        const paymentModal = document.getElementById('paymentModal');
        const closePaymentModal = document.getElementById('closePaymentModal');
        const closePaymentModalBtn = document.getElementById('closePaymentModalBtn');
        
        // Sidebar Toggle
        sidebarToggle.addEventListener('click', () => {
            sidebar.classList.toggle('sidebar-collapsed');
            mainContent.classList.toggle('expanded');
        });
        
        // Role Switching
        roleSelect.addEventListener('change', () => {
            const selectedRole = roleSelect.value;
            currentRole.textContent = roleSelect.options[roleSelect.selectedIndex].text;
            
            // Hide all navs and show the selected one
            document.getElementById('store-manager-nav').style.display = 'none';
            document.getElementById('it-operations-nav').style.display = 'none';
            document.getElementById('floor-staff-nav').style.display = 'none';
            document.getElementById('customer-nav').style.display = 'none';
            
            document.getElementById(`${selectedRole}-nav`).style.display = 'block';
            
            // Set first nav item in the selected role as active
            const firstNavLink = document.querySelector(`#${selectedRole}-nav .nav-link`);
            if (firstNavLink) {
                navLinks.forEach(link => link.classList.remove('active'));
                firstNavLink.classList.add('active');
                
                // Show the corresponding view
                const viewId = firstNavLink.getAttribute('data-view');
                showView(viewId);
            }
        });
        
        // Navigation
        navLinks.forEach(link => {
            link.addEventListener('click', (e) => {
                e.preventDefault();
                
                // Remove active class from all links
                navLinks.forEach(l => l.classList.remove('active'));
                
                // Add active class to clicked link
                link.classList.add('active');
                
                // Show the corresponding view
                const viewId = link.getAttribute('data-view');
                showView(viewId);
                
                // On mobile, hide the sidebar after clicking
                if (window.innerWidth < 992) {
                    sidebar.classList.remove('show');
                }
            });
        });
        
        // Show View
        function showView(viewId) {
            // Hide all views
            document.querySelectorAll('.view-container').forEach(view => {
                view.classList.remove('active');
            });
            
            // Show the selected view
            const viewToShow = document.getElementById(`${viewId}-view`);
            if (viewToShow) {
                viewToShow.classList.add('active');
            }
            
            // Initialize charts if needed
            initializeCharts(viewId);
        }
        
        // Modal Functions
        function showModal(modal) {
            modal.classList.add('show');
            document.body.style.overflow = 'hidden';
        }
        
        function hideModal(modal) {
            modal.classList.remove('show');
            document.body.style.overflow = '';
        }
        
        if (closeProductModal) {
            closeProductModal.addEventListener('click', () => hideModal(productModal));
        }
        
        if (closeProductModalBtn) {
            closeProductModalBtn.addEventListener('click', () => hideModal(productModal));
        }
        
        if (closePaymentModal) {
            closePaymentModal.addEventListener('click', () => hideModal(paymentModal));
        }
        
        if (closePaymentModalBtn) {
            closePaymentModalBtn.addEventListener('click', () => hideModal(paymentModal));
        }
        
        // Product card click handler for details
        document.querySelectorAll('.product-card .btn-outline-secondary').forEach(btn => {
            btn.addEventListener('click', () => {
                showModal(productModal);
            });
        });
        
        // Checkout button click handler
        document.querySelectorAll('.shopping-cart-widget .btn-primary').forEach(btn => {
            btn.addEventListener('click', () => {
                showModal(paymentModal);
            });
        });
        
        // POS payment button click handler
        document.querySelectorAll('.pos-cart-total .btn-lg').forEach(btn => {
            btn.addEventListener('click', () => {
                showModal(paymentModal);
            });
        });
        
        // Mobile Sidebar
        document.addEventListener('click', function(event) {
            const clickedElement = event.target;
            const isInsideSidebar = sidebar.contains(clickedElement);
            const isToggleButton = sidebarToggle.contains(clickedElement);
            
            if (!isInsideSidebar && !isToggleButton && window.innerWidth < 992 && sidebar.classList.contains('show')) {
                sidebar.classList.remove('show');
            }
        });
        
        // Initialize charts for different views
        function initializeCharts(viewId) {
            if (viewId === 'dashboard') {
                // Sales Chart
                const salesCtx = document.getElementById('salesChart');
                if (salesCtx) {
                    const salesChart = new Chart(salesCtx, {
                        type: 'line',
                        data: {
                            labels: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'],
                            datasets: [{
                                label: 'Sales',
                                data: [12500, 15000, 18000, 16500, 21000, 25000, 24500],
                                borderColor: '#3498db',
                                backgroundColor: 'rgba(52, 152, 219, 0.1)',
                                borderWidth: 2,
                                fill: true,
                                tension: 0.4
                            }]
                        },
                        options: {
                            responsive: true,
                            maintainAspectRatio: false,
                            scales: {
                                y: {
                                    beginAtZero: true,
                                    ticks: {
                                        callback: function(value) {
                                            return '$' + value.toLocaleString();
                                        }
                                    }
                                }
                            },
                            plugins: {
                                legend: {
                                    display: false
                                }
                            }
                        }
                    });
                }
                
                // Category Chart
                const categoryCtx = document.getElementById('categoryChart');
                if (categoryCtx) {
                    const categoryChart = new Chart(categoryCtx, {
                        type: 'doughnut',
                        data: {
                            labels: ['Fresh Produce', 'Dairy & Eggs', 'Bakery', 'Beverages', 'Electronics', 'Other'],
                            datasets: [{
                                data: [25, 20, 15, 18, 12, 10],
                                backgroundColor: [
                                    '#2ecc71',
                                    '#3498db',
                                    '#f1c40f',
                                    '#e74c3c',
                                    '#9b59b6',
                                    '#95a5a6'
                                ],
                                borderWidth: 0
                            }]
                        },
                        options: {
                            responsive: true,
                            maintainAspectRatio: false,
                            plugins: {
                                legend: {
                                    position: 'bottom'
                                }
                            }
                        }
                    });
                }
            } else if (viewId === 'system-status') {
                // System Performance Chart
                const performanceCtx = document.getElementById('systemPerformanceChart');
                if (performanceCtx) {
                    const performanceChart = new Chart(performanceCtx, {
                        type: 'line',
                        data: {
                            labels: ['00:00', '03:00', '06:00', '09:00', '12:00', '15:00', '18:00', '21:00'],
                            datasets: [{
                                label: 'CPU Usage',
                                data: [15, 12, 18, 25, 35, 42, 30, 23],
                                borderColor: '#3498db',
                                backgroundColor: 'transparent',
                                borderWidth: 2
                            },
                            {
                                label: 'Memory Usage',
                                data: [28, 30, 32, 45, 50, 48, 42, 40],
                                borderColor: '#2ecc71',
                                backgroundColor: 'transparent',
                                borderWidth: 2
                            },
                            {
                                label: 'Network Traffic',
                                data: [20, 15, 22, 42, 65, 58, 70, 60],
                                borderColor: '#e74c3c',
                                backgroundColor: 'transparent',
                                borderWidth: 2
                            }]
                        },
                        options: {
                            responsive: true,
                            maintainAspectRatio: false,
                            scales: {
                                y: {
                                    beginAtZero: true,
                                    max: 100,
                                    ticks: {
                                        callback: function(value) {
                                            return value + '%';
                                        }
                                    }
                                }
                            }
                        }
                    });
                }
            } else if (viewId === 'tasks') {
                // Task Chart
                const taskCtx = document.getElementById('taskChart');
                if (taskCtx) {
                    const taskChart = new Chart(taskCtx, {
                        type: 'pie',
                        data: {
                            labels: ['Completed', 'In Progress', 'Pending', 'Overdue'],
                            datasets: [{
                                data: [5, 2, 4, 1],
                                backgroundColor: [
                                    '#2ecc71',
                                    '#3498db',
                                    '#f1c40f',
                                    '#e74c3c'
                                ],
                                borderWidth: 0
                            }]
                        },
                        options: {
                            responsive: true,
                            maintainAspectRatio: false,
                            plugins: {
                                legend: {
                                    position: 'bottom'
                                }
                            }
                        }
                    });
                }
            }
        }
        
        // Initialize the default view
        window.addEventListener('DOMContentLoaded', () => {
            // Show default view (Dashboard)
            showView('dashboard');
            
            // Handle mobile sidebar
            if (window.innerWidth < 992) {
                sidebar.classList.add('sidebar-collapsed');
                mainContent.classList.add('expanded');
            }
        });
        
        // Handle window resize
        window.addEventListener('resize', () => {
            if (window.innerWidth < 992) {
                sidebar.classList.add('sidebar-collapsed');
                mainContent.classList.add('expanded');
            } else {
                sidebar.classList.remove('sidebar-collapsed');
                mainContent.classList.remove('expanded');
            }
        });
    </script>
</body>
</html>
