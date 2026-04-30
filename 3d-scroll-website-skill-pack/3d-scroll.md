# 3D Scroll Website Skill Pack

Use for: premium brands, tech companies, creative agencies, innovation-focused businesses.

---

## Setup — React Three Fiber + Drei

```bash
npm install three @react-three/fiber @react-three/drei @react-three/postprocessing
npm install gsap @studio-freight/lenis
```

---

## 1. Lenis Smooth Scroll (required for all 3D scroll sites)

```tsx
// components/layout/SmoothScroll.tsx
'use client'
import { useEffect } from 'react'
import Lenis from '@studio-freight/lenis'

export function SmoothScroll({ children }: { children: React.ReactNode }) {
  useEffect(() => {
    const lenis = new Lenis({
      duration: 1.2,
      easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
      smoothWheel: true,
    })

    function raf(time: number) {
      lenis.raf(time)
      requestAnimationFrame(raf)
    }
    requestAnimationFrame(raf)

    return () => lenis.destroy()
  }, [])

  return <>{children}</>
}
```

---

## 2. Floating 3D Object in Hero

```tsx
// components/3d/FloatingObject.tsx
'use client'
import { Canvas } from '@react-three/fiber'
import { useRef } from 'react'
import { useFrame } from '@react-three/fiber'
import { MeshDistortMaterial, Float } from '@react-three/drei'
import * as THREE from 'three'

function DistortSphere() {
  const meshRef = useRef<THREE.Mesh>(null)

  useFrame((state) => {
    if (!meshRef.current) return
    meshRef.current.rotation.x = state.clock.elapsedTime * 0.2
    meshRef.current.rotation.y = state.clock.elapsedTime * 0.3
  })

  return (
    <Float speed={2} rotationIntensity={0.5} floatIntensity={1}>
      <mesh ref={meshRef}>
        <sphereGeometry args={[1.5, 64, 64]} />
        <MeshDistortMaterial
          color="#6366f1"
          distort={0.4}
          speed={2}
          roughness={0.1}
          metalness={0.8}
        />
      </mesh>
    </Float>
  )
}

export function HeroCanvas() {
  return (
    <Canvas
      camera={{ position: [0, 0, 4], fov: 60 }}
      className="absolute inset-0 pointer-events-none"
      gl={{ antialias: true, alpha: true }}
    >
      <ambientLight intensity={0.5} />
      <pointLight position={[10, 10, 10]} intensity={1} color="#6366f1" />
      <pointLight position={[-10, -10, -10]} intensity={0.5} color="#8b5cf6" />
      <DistortSphere />
    </Canvas>
  )
}
```

**Usage in Hero section:**
```tsx
<section className="relative h-screen flex items-center">
  <HeroCanvas />
  <div className="relative z-10 container mx-auto">
    <h1>Your Headline Here</h1>
  </div>
</section>
```

---

## 3. Scroll-Driven 3D Scene (camera moves on scroll)

```tsx
// components/3d/ScrollScene.tsx
'use client'
import { Canvas, useThree, useFrame } from '@react-three/fiber'
import { useScroll } from '@react-three/drei'
import { useRef } from 'react'
import * as THREE from 'three'

function CameraRig() {
  const { camera } = useThree()
  const scroll = useScroll()

  useFrame(() => {
    // Camera moves forward as user scrolls
    camera.position.z = 5 - scroll.offset * 10
    camera.position.y = scroll.offset * 2
    camera.lookAt(0, 0, 0)
  })

  return null
}

function FloatingParticles() {
  const particlesRef = useRef<THREE.Points>(null)

  useFrame((state) => {
    if (!particlesRef.current) return
    particlesRef.current.rotation.y = state.clock.elapsedTime * 0.05
  })

  const positions = new Float32Array(
    Array.from({ length: 500 * 3 }, () => (Math.random() - 0.5) * 20)
  )

  return (
    <points ref={particlesRef}>
      <bufferGeometry>
        <bufferAttribute attach="attributes-position" args={[positions, 3]} />
      </bufferGeometry>
      <pointsMaterial size={0.05} color="#6366f1" sizeAttenuation />
    </points>
  )
}

export function ScrollScene() {
  return (
    <div className="fixed inset-0 pointer-events-none" style={{ zIndex: -1 }}>
      <Canvas camera={{ position: [0, 0, 5], fov: 75 }}>
        <CameraRig />
        <FloatingParticles />
        <ambientLight intensity={0.3} />
      </Canvas>
    </div>
  )
}
```

---

## 4. 3D Card Tilt Effect (CSS + JS, no Three.js)

```tsx
// components/animations/TiltCard.tsx
'use client'
import { useRef } from 'react'

export function TiltCard({ children, className = '' }: { children: React.ReactNode; className?: string }) {
  const cardRef = useRef<HTMLDivElement>(null)

  const handleMouseMove = (e: React.MouseEvent<HTMLDivElement>) => {
    if (!cardRef.current) return
    const rect = cardRef.current.getBoundingClientRect()
    const x = (e.clientX - rect.left) / rect.width - 0.5
    const y = (e.clientY - rect.top) / rect.height - 0.5
    cardRef.current.style.transform = `
      perspective(1000px) 
      rotateX(${-y * 15}deg) 
      rotateY(${x * 15}deg) 
      scale(1.02)
    `
  }

  const handleMouseLeave = () => {
    if (!cardRef.current) return
    cardRef.current.style.transform = 'perspective(1000px) rotateX(0) rotateY(0) scale(1)'
  }

  return (
    <div
      ref={cardRef}
      onMouseMove={handleMouseMove}
      onMouseLeave={handleMouseLeave}
      className={`transition-transform duration-200 ease-out ${className}`}
      style={{ transformStyle: 'preserve-3d' }}
    >
      {children}
    </div>
  )
}
```

---

## When to Use 3D

| Brand Type | 3D Level | Components to use |
|-----------|---------|-------------------|
| SaaS/Tech | Medium | Floating sphere in hero + particles |
| Creative Agency | High | Full scroll scene + tilt cards |
| Luxury Brand | Low (subtle) | Tilt cards only + gentle parallax |
| Local Business | None | Skip 3D entirely |
| E-commerce | Low | Tilt cards on products |
| Portfolio | High | Full 3D scene |
