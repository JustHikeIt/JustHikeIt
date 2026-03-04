import React from "react";
import { motion } from "framer-motion";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Mountain, MapPin, Phone, Mail } from "lucide-react";

export default function JustHikeIt() {
  return (
    <div className="min-h-screen bg-gradient-to-b from-green-50 to-white text-gray-800">
      {/* Hero Section */}
      <section className="text-center py-20 px-6">
        <motion.h1
          initial={{ opacity: 0, y: -20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.8 }}
          className="text-5xl font-bold mb-4"
        >
          Just Hike It
        </motion.h1>
        <p className="text-lg max-w-2xl mx-auto mb-6">
          Guided hiking adventures for nature lovers, thrill seekers, and explorers. Discover breathtaking trails, hidden waterfalls, and unforgettable mountain views.
        </p>
        <Button className="rounded-2xl px-6 py-3 text-lg">Book a Hike</Button>
      </section>

      {/* About Section */}
      <section className="py-16 px-6 max-w-6xl mx-auto">
        <h2 className="text-3xl font-semibold mb-8 text-center">About Us</h2>
        <p className="text-center max-w-3xl mx-auto">
          At Just Hike It, we specialize in guided mountain hikes, scenic nature walks, and adventure experiences tailored for beginners and experienced hikers alike. Safety, fun, and connection with nature are at the heart of every journey.
        </p>
      </section>

      {/* Services Section */}
      <section className="py-16 px-6 bg-green-100">
        <h2 className="text-3xl font-semibold mb-10 text-center">Our Adventures</h2>
        <div className="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
          <Card className="rounded-2xl shadow-lg">
            <CardContent className="p-6 text-center">
              <Mountain className="mx-auto mb-4" size={40} />
              <h3 className="text-xl font-semibold mb-2">Mountain Trails</h3>
              <p>Explore challenging and rewarding mountain routes with experienced guides.</p>
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow-lg">
            <CardContent className="p-6 text-center">
              <MapPin className="mx-auto mb-4" size={40} />
              <h3 className="text-xl font-semibold mb-2">Scenic Nature Walks</h3>
              <p>Relaxed, family-friendly hikes through forests, rivers, and nature reserves.</p>
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow-lg">
            <CardContent className="p-6 text-center">
              <h3 className="text-xl font-semibold mb-2">Custom Adventures</h3>
              <p>Private group bookings, sunrise hikes, team-building trips, and more.</p>
            </CardContent>
          </Card>
        </div>
      </section>

      {/* Contact Section */}
      <section className="py-16 px-6 max-w-4xl mx-auto text-center">
        <h2 className="text-3xl font-semibold mb-6">Get In Touch</h2>
        <div className="space-y-4">
          <p className="flex items-center justify-center gap-2">
            <Phone size={18} /> +27 00 000 0000
          </p>
          <p className="flex items-center justify-center gap-2">
            <Mail size={18} /> info@justhikeit.com
          </p>
        </div>
        <Button className="mt-6 rounded-2xl px-6 py-3">Enquire Now</Button>
      </section>

      {/* Footer */}
      <footer className="bg-green-600 text-white text-center py-6">
        <p>© {new Date().getFullYear()} Just Hike It. All rights reserved.</p>
      </footer>
    </div>
  );
}

