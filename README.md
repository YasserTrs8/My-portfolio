# My-portfolio
Le sérieux est obligato ici le travail est bien fait
import React, { useState } from 'react';
import { Menu, X, Instagram, Linkedin, Mail, Phone, TrendingUp, Users, MessageCircle, BarChart3, Target, Zap, Youtube, Facebook } from 'lucide-react';

export default function PortfolioCM() {
  const [menuOpen, setMenuOpen] = useState(false);
  const [activeSection, setActiveSection] = useState('accueil');

  const projets = [
    {
      titre: "Chaîne Gaming",
      client: "Créateur de Contenu",
      resultats: "+250% d'abonnés",
      description: "Stratégie de contenu viral et gestion communauté YouTube",
      image: "https://images.unsplash.com/photo-1542751371-adc38448a05e?w=800&h=400&fit=crop"
    },
    {
      titre: "Influenceur Tech",
      client: "YouTubeur Tech",
      resultats: "+180K vues/mois",
      description: "Optimisation SEO YouTube et création de thumbnails engageants",
      image: "https://images.unsplash.com/photo-1611162616305-c69b3fa7fbe0?w=800&h=400&fit=crop"
    },
    {
      titre: "Chaîne Lifestyle",
      client: "Créatrice Lifestyle",
      resultats: "500K impressions",
      description: "Community management multi-plateformes et stratégie de croissance",
      image: "https://images.unsplash.com/photo-1492691527719-9d1e07e534b4?w=800&h=400&fit=crop"
    },
    {
      titre: "Podcast & Vlogs",
      client: "Podcasteur",
      resultats: "+320% engagement",
      description: "Gestion des réseaux sociaux et création de contenu promotionnel",
      image: "https://images.unsplash.com/photo-1478737270239-2f02b77fc618?w=800&h=400&fit=crop"
    },
    {
      titre: "Chaîne Éducative",
      client: "Éducateur Digital",
      resultats: "+150K abonnés",
      description: "Stratégie de contenu éducatif et fidélisation d'audience",
      image: "https://images.unsplash.com/photo-1498050108023-c5249f4df085?w=800&h=400&fit=crop"
    },
    {
      titre: "Fitness Influencer",
      client: "Coach Sportif",
      resultats: "+400% portée",
      description: "Gestion Instagram/YouTube et création de contenus motivants",
      image: "https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=800&h=400&fit=crop"
    }
  ];

  const competences = [
    { nom: "Stratégie Social Media", icon: Target, niveau: 95 },
    { nom: "Création de Contenu", icon: Zap, niveau: 90 },
    { nom: "Community Management", icon: Users, niveau: 92 },
    { nom: "Analyse & Reporting", icon: BarChart3, niveau: 88 },
    { nom: "Gestion de Crise", icon: MessageCircle, niveau: 85 },
    { nom: "Growth Hacking", icon: TrendingUp, niveau: 87 }
  ];

  const scrollToSection = (section) => {
    setActiveSection(section);
    setMenuOpen(false);
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-purple-50 via-white to-blue-50">
      {/* Navigation */}
      <nav className="fixed w-full bg-white/90 backdrop-blur-md shadow-sm z-50">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="flex justify-between items-center h-16">
            <div className="text-2xl font-bold bg-gradient-to-r from-purple-600 to-blue-600 bg-clip-text text-transparent">
              CM Portfolio
            </div>
            
            {/* Menu Desktop */}
            <div className="hidden md:flex space-x-8">
              {['accueil', 'projets', 'compétences', 'contact'].map((item) => (
                <button
                  key={item}
                  onClick={() => scrollToSection(item)}
                  className={`capitalize transition-colors ${
                    activeSection === item
                      ? 'text-purple-600 font-semibold'
                      : 'text-gray-700 hover:text-purple-600'
                  }`}
                >
                  {item}
                </button>
              ))}
            </div>

            {/* Menu Mobile */}
            <button
              className="md:hidden"
              onClick={() => setMenuOpen(!menuOpen)}
            >
              {menuOpen ? <X size={24} /> : <Menu size={24} />}
            </button>
          </div>
        </div>

        {/* Menu Mobile Dropdown */}
        {menuOpen && (
          <div className="md:hidden bg-white border-t">
            <div className="px-4 py-2 space-y-2">
              {['accueil', 'projets', 'compétences', 'contact'].map((item) => (
                <button
                  key={item}
                  onClick={() => scrollToSection(item)}
                  className="block w-full text-left px-4 py-2 capitalize hover:bg-purple-50 rounded"
                >
                  {item}
                </button>
              ))}
            </div>
          </div>
        )}
      </nav>

      {/* Hero Section */}
      <section className="pt-32 pb-20 px-4">
        <div className="max-w-7xl mx-auto">
          <div className="flex flex-col md:flex-row items-center gap-12">
            <div className="flex-1 text-center md:text-left">
              <h1 className="text-5xl md:text-6xl font-bold mb-6 bg-gradient-to-r from-purple-600 via-pink-600 to-blue-600 bg-clip-text text-transparent">
                Yasser Traoré
              </h1>
              <h2 className="text-2xl md:text-3xl font-semibold mb-4 text-gray-800">
                Community Manager
              </h2>
              <p className="text-xl text-gray-700 mb-8">
                Je transforme votre présence digitale en communauté engagée. 
                Spécialisé dans la création de contenu viral et la stratégie social media.
              </p>
              <div className="flex gap-4 justify-center md:justify-start">
                <button 
                  onClick={() => scrollToSection('contact')}
                  className="bg-gradient-to-r from-purple-600 to-blue-600 text-white px-8 py-3 rounded-full font-semibold hover:shadow-lg transform hover:scale-105 transition-all"
                >
                  Me Contacter
                </button>
                <button 
                  onClick={() => scrollToSection('projets')}
                  className="border-2 border-purple-600 text-purple-600 px-8 py-3 rounded-full font-semibold hover:bg-purple-50 transition-all"
                >
                  Mes Projets
                </button>
              </div>
            </div>
            <div className="flex-1">
              <div className="relative">
                <div className="absolute inset-0 bg-gradient-to-r from-purple-400 to-blue-400 rounded-full blur-3xl opacity-30"></div>
                <div className="relative w-80 h-80 mx-auto rounded-full overflow-hidden shadow-2xl border-4 border-white bg-gray-900">
                  <div className="w-full h-full flex items-center justify-center text-white text-6xl font-bold">
                    YT
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Stats Section */}
      <section className="py-16 bg-white">
        <div className="max-w-7xl mx-auto px-4">
          <div className="grid grid-cols-2 md:grid-cols-4 gap-8">
            {[
              { chiffre: "50+", label: "Projets Réalisés" },
              { chiffre: "2M+", label: "Impressions Générées" },
              { chiffre: "98%", label: "Clients Satisfaits" },
              { chiffre: "5+", label: "Années d'Expérience" }
            ].map((stat, idx) => (
              <div key={idx} className="text-center">
                <div className="text-4xl font-bold bg-gradient-to-r from-purple-600 to-blue-600 bg-clip-text text-transparent mb-2">
                  {stat.chiffre}
                </div>
                <div className="text-gray-600">{stat.label}</div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Projets Section */}
      <section className="py-20 px-4">
        <div className="max-w-7xl mx-auto">
          <h2 className="text-4xl font-bold text-center mb-4">Projets Récents</h2>
          <p className="text-center text-gray-600 mb-12">Des collaborations qui ont propulsé des créateurs de contenu</p>
          
          <div className="grid md:grid-cols-3 gap-8">
            {projets.map((projet, idx) => (
              <div
                key={idx}
                className="bg-white rounded-2xl overflow-hidden shadow-lg hover:shadow-2xl transform hover:-translate-y-2 transition-all duration-300"
              >
                <div className="relative h-48 overflow-hidden">
                  <img
                    src={projet.image}
                    alt={projet.titre}
                    className="w-full h-full object-cover hover:scale-110 transition-transform duration-500"
                  />
                  <div className="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>
                </div>
                <div className="p-6">
                  <h3 className="text-xl font-bold mb-2">{projet.titre}</h3>
                  <p className="text-purple-600 font-semibold mb-2">{projet.client}</p>
                  <p className="text-gray-600 mb-4">{projet.description}</p>
                  <div className="bg-gradient-to-r from-purple-100 to-blue-100 rounded-lg p-3">
                    <p className="text-sm font-semibold text-purple-700">
                      📈 {projet.resultats}
                    </p>
                  </div>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Compétences Section */}
      <section className="py-20 px-4 bg-gradient-to-br from-purple-50 to-blue-50">
        <div className="max-w-7xl mx-auto">
          <h2 className="text-4xl font-bold text-center mb-4">Compétences</h2>
          <p className="text-center text-gray-600 mb-12">Mon expertise au service de votre croissance</p>
          
          <div className="grid md:grid-cols-2 gap-8">
            {competences.map((comp, idx) => {
              const Icon = comp.icon;
              return (
                <div key={idx} className="bg-white rounded-xl p-6 shadow-lg">
                  <div className="flex items-center mb-4">
                    <div className="bg-gradient-to-r from-purple-500 to-blue-500 p-3 rounded-lg mr-4">
                      <Icon className="text-white" size={24} />
                    </div>
                    <span className="font-semibold text-lg">{comp.nom}</span>
                  </div>
                  <div className="relative h-3 bg-gray-200 rounded-full overflow-hidden">
                    <div
                      className="absolute h-full bg-gradient-to-r from-purple-600 to-blue-600 rounded-full transition-all duration-1000"
                      style={{ width: `${comp.niveau}%` }}
                    ></div>
                  </div>
                  <span className="text-sm text-gray-600 mt-2 block text-right">{comp.niveau}%</span>
                </div>
              );
            })}
          </div>
        </div>
      </section>

      {/* Contact Section */}
      <section className="py-20 px-4">
        <div className="max-w-4xl mx-auto">
          <div className="bg-gradient-to-r from-purple-600 to-blue-600 rounded-3xl p-12 text-white text-center shadow-2xl">
            <h2 className="text-4xl font-bold mb-6">Travaillons Ensemble</h2>
            <p className="text-xl mb-8 opacity-90">
              Prêt(e) à booster votre présence sur les réseaux sociaux ?
            </p>
            
            <div className="flex flex-wrap justify-center gap-6 mb-8">
              <a href="https://wa.me/22654962377" target="_blank" rel="noopener noreferrer" className="flex items-center gap-2 bg-white/20 hover:bg-white/30 px-6 py-3 rounded-full transition-all">
                <Phone size={20} />
                <span>+226 54 96 23 77</span>
              </a>
              <a href="mailto:yasser.traore@example.com" className="flex items-center gap-2 bg-white/20 hover:bg-white/30 px-6 py-3 rounded-full transition-all">
                <Mail size={20} />
                <span>yasser.traore@example.com</span>
              </a>
            </div>

            <div className="flex justify-center gap-6">
              <a href="https://www.facebook.com/share/1BFHx3eyNx/" target="_blank" rel="noopener noreferrer" className="bg-white/20 hover:bg-white/30 p-4 rounded-full transition-all transform hover:scale-110">
                <Facebook size={24} />
              </a>
              <a href="https://www.linkedin.com/in/yasser-traore-358831396" target="_blank" rel="noopener noreferrer" className="bg-white/20 hover:bg-white/30 p-4 rounded-full transition-all transform hover:scale-110">
                <Linkedin size={24} />
              </a>
              <a href="https://www.youtube.com/@Yasser_Trs" target="_blank" rel="noopener noreferrer" className="bg-white/20 hover:bg-white/30 p-4 rounded-full transition-all transform hover:scale-110">
                <Youtube size={24} />
              </a>
              <a href="https://www.facebook.com/share/1GgP9Fy14k/" target="_blank" rel="noopener noreferrer" className="bg-white/20 hover:bg-white/30 p-4 rounded-full transition-all transform hover:scale-110">
                <Instagram size={24} />
              </a>
            </div>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-gray-900 text-white py-8 px-4">
        <div className="max-w-7xl mx-auto text-center">
          <p className="text-gray-400">
            © 2024 Yasser Traoré - Community Manager. Tous droits réservés.
          </p>
        </div>
      </footer>
    </div>
  );
}
