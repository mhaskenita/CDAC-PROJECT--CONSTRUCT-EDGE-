# Spring Boot CRUD Operations - Complete Code Sample

This document provides a complete example of how to implement CRUD (Create, Read, Update, Delete) operations in Spring Boot for the Construction Management System.

## 📋 Table of Contents

1. [Entity Class](#entity-class)
2. [Repository Interface](#repository-interface)
3. [Service Class](#service-class)
4. [Controller Class](#controller-class)
5. [DTO Classes](#dto-classes)
6. [Exception Handling](#exception-handling)
7. [Complete CRUD Example](#complete-crud-example)

---

## Entity Class

```java
package com.construction.entity;

import jakarta.persistence.*;
import lombok.Data;
import java.math.BigDecimal;
import java.time.LocalDateTime;

@Entity
@Table(name = "materials")
@Data
public class Material {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(columnDefinition = "TEXT")
    private String description;

    private String category;
    private String unit;
    private Integer quantity;
    
    @Column(name = "min_quantity")
    private Integer minQuantity;
    
    @Column(name = "unit_price")
    private BigDecimal unitPrice;
    
    @Column(name = "supplier_name")
    private String supplierName;
    
    @Column(name = "supplier_contact")
    private String supplierContact;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "project_id")
    private Project project;

    @Column(name = "created_at")
    private LocalDateTime createdAt;

    @Column(name = "updated_at")
    private LocalDateTime updatedAt;

    @PrePersist
    protected void onCreate() {
        createdAt = LocalDateTime.now();
        updatedAt = LocalDateTime.now();
    }

    @PreUpdate
    protected void onUpdate() {
        updatedAt = LocalDateTime.now();
    }
}
```

---

## Repository Interface

```java
package com.construction.repository;

import com.construction.entity.Material;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;
import java.util.List;

@Repository
public interface MaterialRepository extends JpaRepository<Material, Long> {
    
    // Basic CRUD methods (inherited from JpaRepository)
    // save(), findById(), findAll(), deleteById(), etc.
    
    // Custom query methods
    List<Material> findByProjectId(Long projectId);
    List<Material> findByCategory(String category);
    List<Material> findByQuantityLessThanEqual(Integer quantity);
    List<Material> findByNameContainingIgnoreCase(String name);
    List<Material> findBySupplierName(String supplierName);
    
    // Custom queries with @Query annotation
    @Query("SELECT m FROM Material m WHERE m.quantity <= m.minQuantity")
    List<Material> findLowStockMaterials();
    
    @Query("SELECT m FROM Material m WHERE m.name LIKE %:name% OR m.description LIKE %:description%")
    List<Material> searchMaterials(@Param("name") String name, @Param("description") String description);
    
    @Query("SELECT COUNT(m) FROM Material m WHERE m.quantity <= m.minQuantity")
    long countLowStockMaterials();
    
    @Query("SELECT m FROM Material m WHERE m.unitPrice BETWEEN :minPrice AND :maxPrice")
    List<Material> findByPriceRange(@Param("minPrice") BigDecimal minPrice, @Param("maxPrice") BigDecimal maxPrice);
}
```

---

## Service Class

```java
package com.construction.service;

import com.construction.entity.Material;
import com.construction.repository.MaterialRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

@Service
@RequiredArgsConstructor
@Transactional
public class MaterialService {
    
    private final MaterialRepository materialRepository;

    // CREATE - Save new material
    public Material createMaterial(Material material) {
        // Validate material data
        validateMaterial(material);
        
        // Set default values if not provided
        if (material.getQuantity() == null) {
            material.setQuantity(0);
        }
        if (material.getMinQuantity() == null) {
            material.setMinQuantity(10);
        }
        
        return materialRepository.save(material);
    }

    // READ - Get material by ID
    public Optional<Material> getMaterialById(Long id) {
        return materialRepository.findById(id);
    }

    // READ - Get all materials
    public List<Material> getAllMaterials() {
        return materialRepository.findAll();
    }

    // READ - Get materials by project
    public List<Material> getMaterialsByProject(Long projectId) {
        return materialRepository.findByProjectId(projectId);
    }

    // READ - Get materials by category
    public List<Material> getMaterialsByCategory(String category) {
        return materialRepository.findByCategory(category);
    }

    // READ - Get low stock materials
    public List<Material> getLowStockMaterials() {
        return materialRepository.findLowStockMaterials();
    }

    // READ - Search materials
    public List<Material> searchMaterials(String name, String description) {
        return materialRepository.searchMaterials(name, description);
    }

    // UPDATE - Update material
    public Material updateMaterial(Long id, Material materialDetails) {
        Material material = materialRepository.findById(id)
                .orElseThrow(() -> new RuntimeException("Material not found with id: " + id));
        
        // Update fields
        material.setName(materialDetails.getName());
        material.setDescription(materialDetails.getDescription());
        material.setCategory(materialDetails.getCategory());
        material.setUnit(materialDetails.getUnit());
        material.setQuantity(materialDetails.getQuantity());
        material.setMinQuantity(materialDetails.getMinQuantity());
        material.setUnitPrice(materialDetails.getUnitPrice());
        material.setSupplierName(materialDetails.getSupplierName());
        material.setSupplierContact(materialDetails.getSupplierContact());
        material.setProject(materialDetails.getProject());
        
        return materialRepository.save(material);
    }

    // UPDATE - Update material quantity
    public Material updateMaterialQuantity(Long id, Integer newQuantity) {
        Material material = materialRepository.findById(id)
                .orElseThrow(() -> new RuntimeException("Material not found with id: " + id));
        
        if (newQuantity < 0) {
            throw new RuntimeException("Quantity cannot be negative");
        }
        
        material.setQuantity(newQuantity);
        return materialRepository.save(material);
    }

    // DELETE - Delete material
    public void deleteMaterial(Long id) {
        if (!materialRepository.existsById(id)) {
            throw new RuntimeException("Material not found with id: " + id);
        }
        materialRepository.deleteById(id);
    }

    // Business Logic Methods
    public boolean isLowStock(Long materialId) {
        Material material = materialRepository.findById(materialId)
                .orElseThrow(() -> new RuntimeException("Material not found"));
        return material.getQuantity() <= material.getMinQuantity();
    }

    public BigDecimal getTotalInventoryValue() {
        return materialRepository.findAll().stream()
                .map(material -> material.getUnitPrice().multiply(BigDecimal.valueOf(material.getQuantity())))
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public long countLowStockMaterials() {
        return materialRepository.countLowStockMaterials();
    }

    // Validation method
    private void validateMaterial(Material material) {
        if (material.getName() == null || material.getName().trim().isEmpty()) {
            throw new RuntimeException("Material name is required");
        }
        if (material.getCategory() == null || material.getCategory().trim().isEmpty()) {
            throw new RuntimeException("Material category is required");
        }
        if (material.getUnit() == null || material.getUnit().trim().isEmpty()) {
            throw new RuntimeException("Material unit is required");
        }
        if (material.getUnitPrice() == null || material.getUnitPrice().compareTo(BigDecimal.ZERO) < 0) {
            throw new RuntimeException("Unit price must be positive");
        }
    }
}
```

---

## Controller Class

```java
package com.construction.controller;

import com.construction.entity.Material;
import com.construction.service.MaterialService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.math.BigDecimal;
import java.util.List;

@RestController
@RequestMapping("/materials")
@RequiredArgsConstructor
@CrossOrigin(origins = "http://localhost:5173")
public class MaterialController {
    
    private final MaterialService materialService;

    // CREATE - Create new material
    @PostMapping
    public ResponseEntity<Material> createMaterial(@RequestBody Material material) {
        try {
            Material createdMaterial = materialService.createMaterial(material);
            return ResponseEntity.status(HttpStatus.CREATED).body(createdMaterial);
        } catch (Exception e) {
            return ResponseEntity.badRequest().build();
        }
    }

    // READ - Get all materials
    @GetMapping
    public ResponseEntity<List<Material>> getAllMaterials() {
        List<Material> materials = materialService.getAllMaterials();
        return ResponseEntity.ok(materials);
    }

    // READ - Get material by ID
    @GetMapping("/{id}")
    public ResponseEntity<Material> getMaterialById(@PathVariable Long id) {
        return materialService.getMaterialById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    // READ - Get materials by project
    @GetMapping("/project/{projectId}")
    public ResponseEntity<List<Material>> getMaterialsByProject(@PathVariable Long projectId) {
        List<Material> materials = materialService.getMaterialsByProject(projectId);
        return ResponseEntity.ok(materials);
    }

    // READ - Get materials by category
    @GetMapping("/category/{category}")
    public ResponseEntity<List<Material>> getMaterialsByCategory(@PathVariable String category) {
        List<Material> materials = materialService.getMaterialsByCategory(category);
        return ResponseEntity.ok(materials);
    }

    // READ - Get low stock materials
    @GetMapping("/low-stock")
    public ResponseEntity<List<Material>> getLowStockMaterials() {
        List<Material> materials = materialService.getLowStockMaterials();
        return ResponseEntity.ok(materials);
    }

    // READ - Search materials
    @GetMapping("/search")
    public ResponseEntity<List<Material>> searchMaterials(
            @RequestParam(required = false) String name,
            @RequestParam(required = false) String description) {
        List<Material> materials = materialService.searchMaterials(name, description);
        return ResponseEntity.ok(materials);
    }

    // READ - Get total inventory value
    @GetMapping("/total-value")
    public ResponseEntity<BigDecimal> getTotalInventoryValue() {
        BigDecimal totalValue = materialService.getTotalInventoryValue();
        return ResponseEntity.ok(totalValue);
    }

    // READ - Count low stock materials
    @GetMapping("/count/low-stock")
    public ResponseEntity<Long> countLowStockMaterials() {
        long count = materialService.countLowStockMaterials();
        return ResponseEntity.ok(count);
    }

    // UPDATE - Update material
    @PutMapping("/{id}")
    public ResponseEntity<Material> updateMaterial(@PathVariable Long id, @RequestBody Material material) {
        try {
            Material updatedMaterial = materialService.updateMaterial(id, material);
            return ResponseEntity.ok(updatedMaterial);
        } catch (Exception e) {
            return ResponseEntity.notFound().build();
        }
    }

    // UPDATE - Update material quantity
    @PutMapping("/{id}/quantity")
    public ResponseEntity<Material> updateMaterialQuantity(
            @PathVariable Long id,
            @RequestParam Integer quantity) {
        try {
            Material updatedMaterial = materialService.updateMaterialQuantity(id, quantity);
            return ResponseEntity.ok(updatedMaterial);
        } catch (Exception e) {
            return ResponseEntity.badRequest().build();
        }
    }

    // DELETE - Delete material
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteMaterial(@PathVariable Long id) {
        try {
            materialService.deleteMaterial(id);
            return ResponseEntity.ok().build();
        } catch (Exception e) {
            return ResponseEntity.notFound().build();
        }
    }

    // Business Logic - Check if material is low stock
    @GetMapping("/{id}/is-low-stock")
    public ResponseEntity<Boolean> isLowStock(@PathVariable Long id) {
        try {
            boolean isLowStock = materialService.isLowStock(id);
            return ResponseEntity.ok(isLowStock);
        } catch (Exception e) {
            return ResponseEntity.notFound().build();
        }
    }
}
```

---

## DTO Classes

```java
package com.construction.dto;

import lombok.Data;
import java.math.BigDecimal;

@Data
public class MaterialDto {
    private Long id;
    private String name;
    private String description;
    private String category;
    private String unit;
    private Integer quantity;
    private Integer minQuantity;
    private BigDecimal unitPrice;
    private String supplierName;
    private String supplierContact;
    private Long projectId;
    private String projectName;
    private BigDecimal totalValue;
    private String status; // "In Stock", "Low Stock", "Critical", "Out of Stock"
}

@Data
public class CreateMaterialRequest {
    private String name;
    private String description;
    private String category;
    private String unit;
    private Integer quantity;
    private Integer minQuantity;
    private BigDecimal unitPrice;
    private String supplierName;
    private String supplierContact;
    private Long projectId;
}

@Data
public class UpdateMaterialRequest {
    private String name;
    private String description;
    private String category;
    private String unit;
    private Integer quantity;
    private Integer minQuantity;
    private BigDecimal unitPrice;
    private String supplierName;
    private String supplierContact;
    private Long projectId;
}
```

---

## Exception Handling

```java
package com.construction.exception;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ControllerAdvice;
import org.springframework.web.bind.annotation.ExceptionHandler;

@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(RuntimeException.class)
    public ResponseEntity<ErrorResponse> handleRuntimeException(RuntimeException e) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.BAD_REQUEST.value(),
            e.getMessage(),
            System.currentTimeMillis()
        );
        return ResponseEntity.badRequest().body(error);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleException(Exception e) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.INTERNAL_SERVER_ERROR.value(),
            "An unexpected error occurred",
            System.currentTimeMillis()
        );
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(error);
    }
}

@Data
@AllArgsConstructor
class ErrorResponse {
    private int status;
    private String message;
    private long timestamp;
}
```

---

## Complete CRUD Example

### 1. Create Material
```bash
POST http://localhost:8080/api/materials
Content-Type: application/json

{
    "name": "Portland Cement",
    "description": "High-quality construction cement",
    "category": "Materials",
    "unit": "bags",
    "quantity": 150,
    "minQuantity": 50,
    "unitPrice": 12.50,
    "supplierName": "BuildMart Supply",
    "supplierContact": "+1-555-SUPPLY",
    "projectId": 1
}
```

### 2. Read Material
```bash
GET http://localhost:8080/api/materials/1
```

### 3. Update Material
```bash
PUT http://localhost:8080/api/materials/1
Content-Type: application/json

{
    "name": "Portland Cement",
    "description": "High-quality construction cement",
    "category": "Materials",
    "unit": "bags",
    "quantity": 100,
    "minQuantity": 50,
    "unitPrice": 12.50,
    "supplierName": "BuildMart Supply",
    "supplierContact": "+1-555-SUPPLY",
    "projectId": 1
}
```

### 4. Delete Material
```bash
DELETE http://localhost:8080/api/materials/1
```

### 5. Search Materials
```bash
GET http://localhost:8080/api/materials/search?name=cement&description=construction
```

### 6. Get Low Stock Materials
```bash
GET http://localhost:8080/api/materials/low-stock
```

---

## Key Features

1. **Complete CRUD Operations**: Create, Read, Update, Delete
2. **Custom Queries**: Using @Query annotation
3. **Validation**: Input validation in service layer
4. **Exception Handling**: Global exception handler
5. **DTO Pattern**: Separate DTOs for requests/responses
6. **Business Logic**: Inventory management features
7. **RESTful API**: Proper HTTP methods and status codes
8. **CORS Support**: Cross-origin resource sharing
9. **Transaction Management**: @Transactional annotation
10. **Audit Trail**: Created/updated timestamps

This pattern can be applied to all entities in the Construction Management System (Users, Projects, Tasks, Attendance, etc.). 