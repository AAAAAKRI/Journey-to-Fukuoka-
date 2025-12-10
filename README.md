<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Journey to Fukuoka | STARLUX Style</title>
    <script src="https://unpkg.com/react@18/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        starlux: {
                            dark: '#2B2825',    // 機艙深棕
                            card: '#3D3834',    // 卡片底色
                            gold: '#A38F6D',    // 星宇金
                            accent: '#C5A678',  // 香檳金
                            text: '#E5E5E5',    // 內文灰白
                            sub: '#9CA3AF'      // 次要文字
                        }
                    },
                    fontFamily: {
                        sans: ['Helvetica Neue', 'Arial', 'sans-serif'],
                        serif: ['Playfair Display', 'serif'] // 高級感標題字
                    },
                    backdropBlur: {
                        xs: '2px',
                    }
                }
            }
        }
    </script>
    <style>
        body { 
            background-color: #1F1C1A; 
            color: #E5E5E5;
            -webkit-font-smoothing: antialiased;
        }
        /* 隱藏捲軸但保留功能 */
        .hide-scrollbar::-webkit-scrollbar { display: none; }
        .hide-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        
        /* 玻璃擬態 */
        .glass {
            background: rgba(61, 56, 52, 0.7);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(163, 143, 109, 0.15);
        }
        
        /* 金屬光澤漸層文字 */
        .text-gold-gradient {
            background: linear-gradient(135deg, #DFC697 0%, #A38F6D 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .animate-fade-up { animation: fadeUp 0.6s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
        @keyframes fadeUp { 
            from { opacity: 0; transform: translateY(20px); } 
            to { opacity: 1; transform: translateY(0); } 
        }

        /* Loading Animation */
        .typing-dot {
            animation: typing 1.4s infinite ease-in-out both;
        }
        .typing-dot:nth-child(1) { animation-delay: -0.32s; }
        .typing-dot:nth-child(2) { animation-delay: -0.16s; }
        @keyframes typing {
            0%, 80%, 100% { transform: scale(0); }
            40% { transform: scale(1); }
        }
    </style>
</head>
<body>
    <div id="root" class="h-screen flex flex-col items-center justify-center text-starlux-gold">
        <div class="text-2xl font-serif mb-4">Loading Journey...</div>
        <div class="flex gap-2">
            <div class="w-2 h-2 bg-starlux-gold rounded-full typing-dot"></div>
            <div class="w-2 h-2 bg-starlux-gold rounded-full typing-dot"></div>
            <div class="w-2 h-2 bg-starlux-gold rounded-full typing-dot"></div>
        </div>
        <p class="mt-8 text-starlux-sub text-sm px-8 text-center">如果畫面卡住，請嘗試使用電腦瀏覽器開啟。</p>
    </div>

    <script type="text/babel">
        const { useState, useEffect, useRef } = React;

        // --- Data ---
        const tripData = {
            days: [
                {
                    id: 1,
                    date: "Apr 01",
                    day: "Wed",
                    title: "Arrival & Hakata",
                    subtitle: "初抵博多・昭和風情",
                    weather: { temp: "19°C", icon: "fa-cloud-sun", dress: "薄長袖 + 風衣" },
                    events: [
                        { time: "13:15", title: "Landing", type: "flight", detail: "抵達福岡機場 (FUK)", subDetail: "出關後搭計程車直達飯店", location: "Fukuoka Airport" },
                        { time: "14:30", title: "Check-in", type: "hotel", detail: "Monterey La Soeur Fukuoka", subDetail: "寄放行李，出示護照", location: "Hotel Monterey La Soeur Fukuoka", lat: 33.5894, lng: 130.3957 },
                        { time: "16:00", title: "Culture Walk", type: "spot", detail: "櫛田神社 & 川端通", subDetail: "參拜守護神，吃紅豆湯", location: "Kushida Shrine", lat: 33.5930, lng: 130.4105 },
                        { time: "18:00", title: "Dinner", type: "food", detail: "屋台體驗 / 釣船茶屋", subDetail: "感受博多路邊攤文化", location: "Nakasu Yatai", lat: 33.5923, lng: 130.4072 },
                        { time: "20:00", title: "Shopping", type: "shop", detail: "唐吉訶德 中洲店", subDetail: "購買休足時間備戰", location: "Don Quijote Fukuoka Tenjin", lat: 33.5876, lng: 130.3996 }
                    ]
                },
                {
                    id: 2,
                    date: "Apr 02",
                    day: "Thu",
                    title: "Yanagawa & Dazaifu",
                    subtitle: "水鄉柳川・太宰府",
                    weather: { temp: "20°C", icon: "fa-sun", dress: "舒適便鞋" },
                    events: [
                        { time: "10:00", title: "Departure", type: "transport", detail: "西鐵天神站", subDetail: "購買『太宰府柳川觀光套票』", location: "Nishitetsu Fukuoka (Tenjin) Station", lat: 33.5898, lng: 130.4005 },
                        { time: "11:30", title: "Activity", type: "activity", detail: "柳川遊船 (70min)", subDetail: "聽船夫唱歌，欣賞水鄉", location: "Yanagawa River Punting", lat: 33.1617, lng: 130.4137 },
                        { time: "13:00", title: "Lunch", type: "food", detail: "蒸籠鰻魚飯", subDetail: "若元屋 或 本吉屋", location: "Wakamatsuya", lat: 33.1594, lng: 130.4038 },
                        { time: "15:30", title: "Culture", type: "spot", detail: "太宰府天滿宮", subDetail: "梅枝餅、隈研吾星巴克", location: "Dazaifu Tenmangu", lat: 33.5215, lng: 130.5349 },
                        { time: "18:30", title: "Dinner", type: "food", detail: "博多牛腸鍋", subDetail: "前田屋 (已預約)", location: "Maedaya Daimyo", lat: 33.5878, lng: 130.3965 }
                    ]
                },
                {
                    id: 3,
                    date: "Apr 03",
                    day: "Fri",
                    title: "Premium Dining",
                    subtitle: "極致味蕾・購物日",
                    weather: { temp: "21°C", icon: "fa-cloud", dress: "輕便時尚" },
                    events: [
                        { time: "09:00", title: "Breakfast", type: "food", detail: "Park South Sandwich", subDetail: "外帶三明治去野餐", location: "Park South Sandwich FUKUOKA", lat: 33.5888, lng: 130.3960 },
                        { time: "10:00", title: "Sakura", type: "spot", detail: "舞鶴公園 賞櫻", subDetail: "搭計程車前往", location: "Maizuru Park", lat: 33.5847, lng: 130.3831 },
                        { time: "11:30", title: "Lunch", type: "food", detail: "燒肉處 石原牛", subDetail: "★預約制包廂 頂級和牛", location: "Ishihara Gyu", lat: 33.5945, lng: 130.4068 },
                        { time: "14:00", title: "Free Time", type: "shop", detail: "購物分流", subDetail: "父母: 飯店午睡 | 兄妹: PARCO", location: "Fukuoka PARCO", lat: 33.5900, lng: 130.3980 },
                        { time: "19:00", title: "Dinner", type: "food", detail: "博多華味鳥", subDetail: "水炊雞 天神西通店", location: "Hanamidori Tenjin Nishidori", lat: 33.5875, lng: 130.3970 }
                    ]
                },
                {
                    id: 4,
                    date: "Apr 04",
                    day: "Sat",
                    title: "Hita Onsen Journey",
                    subtitle: "溫泉酒鄉・日田",
                    weather: { temp: "18°C", icon: "fa-mountain", dress: "山區微涼" },
                    events: [
                        { time: "09:00", title: "Breakfast", type: "food", detail: "博多站 鐵路便當", subDetail: "帶上火車享用", location: "Hakata Station", lat: 33.5897, lng: 130.4207 },
                        { time: "09:17", title: "Train", type: "transport", detail: "JR 由布院之森 1號", subDetail: "車上喝柚子胡椒啤酒", location: "Hakata Station", lat: 33.5897, lng: 130.4207 },
                        { time: "11:00", title: "Lunch", type: "food", detail: "SAPPORO 啤酒園", subDetail: "燒肉午餐 & 巨人博物館 ANNEX", location: "Sapporo Beer Kyushu Hita Brewery", lat: 33.3180, lng: 130.9250 },
                        { time: "14:00", title: "Old Town", type: "spot", detail: "豆田町 & 薰長酒造", subDetail: "漫步老街，清酒試飲", location: "Kuncho Sake Brewery", lat: 33.3283, lng: 130.9333 },
                        { time: "16:30", title: "Check-in", type: "hotel", detail: "Mikuma Hotel", subDetail: "頂樓露天溫泉，會席料理", location: "Mikuma Hotel", lat: 33.3150, lng: 130.9380 }
                    ]
                },
                {
                    id: 5,
                    date: "Apr 05",
                    day: "Sun",
                    title: "Departure",
                    subtitle: "晨湯・直達機場",
                    weather: { temp: "19°C", icon: "fa-sun", dress: "舒適服裝" },
                    events: [
                        { time: "08:00", title: "Morning Walk", type: "spot", detail: "龜山公園", subDetail: "飯店附近晨間賞櫻", location: "Kizan Park", lat: 33.3130, lng: 130.9360 },
                        { time: "10:18", title: "Bus", type: "transport", detail: "高速巴士往機場", subDetail: "日田巴士中心 (需提早排隊)", location: "Hita Bus Center", lat: 33.3205, lng: 130.9400 },
                        { time: "12:00", title: "Shopping", type: "shop", detail: "福岡機場 免稅店", subDetail: "最後補貨", location: "Fukuoka Airport International Terminal", lat: 33.5930, lng: 130.4460 },
                        { time: "16:00", title: "Take off", type: "flight", detail: "AirAsia 回程", subDetail: "再見福岡", location: "Fukuoka Airport", lat: 33.5859, lng: 130.4501 }
                    ]
                }
            ]
        };

        const phrases = [
            { jp: "海鮮が食べられません", cn: "我不吃海鮮 (給女兒用)" },
            { jp: "お湯をください", cn: "請給我熱水 (給爸媽用)" },
            { jp: "お会計をお願いします", cn: "請結帳" },
            { jp: "トイレはどこですか", cn: "廁所在哪裡？" },
            { jp: "写真を撮ってもらえますか", cn: "可以幫我們拍照嗎？" },
        ];

        // --- Components ---

        const NavHeader = ({ activeTab, setActiveTab }) => (
            <div className="pt-12 pb-6 px-6 sticky top-0 z-20 bg-[#1F1C1A]/95 backdrop-blur-md border-b border-[#3D3834]">
                <div className="flex justify-between items-center mb-6">
                    <div>
                        <p className="text-starlux-gold text-xs tracking-[0.2em] uppercase font-bold">Fukuoka 2026</p>
                        <h1 className="text-2xl font-serif text-white mt-1">Travel Log</h1>
                    </div>
                    <div className="w-10 h-10 rounded-full border-2 border-starlux-gold/30 p-0.5">
                        <img src="https://api.dicebear.com/7.x/miniavs/svg?seed=Felix" className="rounded-full bg-starlux-card" />
                    </div>
                </div>
                <div className="flex gap-6 text-sm font-medium overflow-x-auto hide-scrollbar">
                    {[
                        { id: 'itinerary', label: 'Itinerary' },
                        { id: 'wallet', label: 'Budget' },
                        { id: 'translate', label: 'Assist' }
                    ].map(tab => (
                        <button
                            key={tab.id}
                            onClick={() => setActiveTab(tab.id)}
                            className={`pb-2 transition-all duration-300 relative whitespace-nowrap ${
                                activeTab === tab.id ? 'text-starlux-accent' : 'text-starlux-sub'
                            }`}
                        >
                            {tab.label}
                            {activeTab === tab.id && (
                                <div className="absolute bottom-0 left-0 w-full h-0.5 bg-starlux-accent shadow-[0_0_10px_#C5A678]"></div>
                            )}
                        </button>
                    ))}
                </div>
            </div>
        );

        const DateSelector = ({ days, selectedDay, setSelectedDay }) => (
            <div className="flex gap-3 px-6 py-4 overflow-x-auto hide-scrollbar">
                {days.map(day => (
                    <button
                        key={day.id}
                        onClick={() => setSelectedDay(day.id)}
                        className={`flex-shrink-0 w-16 h-20 rounded-xl flex flex-col items-center justify-center border transition-all duration-300 ${
                            selectedDay === day.id
                            ? 'bg-starlux-gold border-starlux-gold text-starlux-dark shadow-[0_0_15px_rgba(163,143,109,0.3)]'
                            : 'glass border-starlux-gold/20 text-starlux-sub hover:border-starlux-gold/50'
                        }`}
                    >
                        <span className="text-xs font-bold uppercase">{day.day}</span>
                        <span className="text-xl font-bold font-serif">{day.date.split(' ')[1]}</span>
                    </button>
                ))}
            </div>
        );

        const WeatherCard = ({ weather }) => (
            <div className="mx-6 mb-6 p-5 glass rounded-2xl relative overflow-hidden group">
                <div className="absolute top-0 right-0 w-32 h-32 bg-starlux-gold/10 rounded-full blur-3xl -mr-10 -mt-10"></div>
                <div className="relative z-10 flex justify-between items-center">
                    <div>
                        <div className="flex items-center gap-2 text-starlux-accent mb-1">
                            <i className="fas fa-location-arrow text-xs"></i>
                            <span className="text-xs tracking-wider uppercase font-bold">Weather Forecast</span>
                        </div>
                        <h2 className="text-3xl font-serif text-white">{weather.temp}</h2>
                        <div className="mt-2 flex items-center gap-2 text-sm text-starlux-sub">
                            <i className="fas fa-shirt"></i>
                            <span>{weather.dress}</span>
                        </div>
                    </div>
                    <div className="text-4xl text-starlux-gold drop-shadow-lg">
                        <i className={`fas ${weather.icon}`}></i>
                    </div>
                </div>
            </div>
        );

        const TimelineItem = ({ event, isLast }) => {
            const [expanded, setExpanded] = useState(false);

            const getIcon = (type) => {
                const map = {
                    flight: 'fa-plane-up', hotel: 'fa-bed', transport: 'fa-train-subway',
                    food: 'fa-utensils', spot: 'fa-camera', shop: 'fa-bag-shopping', activity: 'fa-person-running'
                };
                return map[type] || 'fa-circle';
            };

            return (
                <div className="flex gap-4 relative pl-2 group">
                    {/* Time Column */}
                    <div className="w-14 pt-1 text-right flex-shrink-0">
                        <span className="text-starlux-accent font-bold text-sm font-serif tracking-wider">{event.time}</span>
                    </div>

                    {/* Timeline Line */}
                    <div className="flex flex-col items-center">
                        <div className={`w-3 h-3 rounded-full border-2 border-starlux-gold bg-starlux-dark z-10 group-hover:bg-starlux-gold transition-colors duration-300`}></div>
                        {!isLast && <div className="w-[1px] flex-1 bg-starlux-card my-1"></div>}
                    </div>

                    {/* Content Card */}
                    <div className="flex-1 pb-8">
                        <div 
                            onClick={() => setExpanded(!expanded)}
                            className="glass p-4 rounded-xl border border-white/5 active:scale-[0.98] transition-transform duration-200 cursor-pointer"
                        >
                            <div className="flex justify-between items-start">
                                <div>
                                    <h3 className="text-white font-bold text-lg leading-tight">{event.title}</h3>
                                    <p className="text-starlux-gold text-sm mt-1">{event.detail}</p>
                                </div>
                                <i className={`fas ${getIcon(event.type)} text-starlux-sub/50 text-xl`}></i>
                            </div>
                            
                            {/* Expandable Details */}
                            {expanded && (
                                <div className="mt-4 pt-4 border-t border-white/10 animate-fade-up">
                                    <p className="text-sm text-starlux-sub mb-3 flex gap-2">
                                        <i className="fas fa-circle-info mt-1 text-xs"></i>
                                        {event.subDetail}
                                    </p>
                                    
                                    {event.type === 'shop' && (
                                        <button className="w-full mb-2 bg-starlux-card hover:bg-starlux-card/80 text-starlux-gold py-2 rounded text-xs font-bold tracking-wider border border-starlux-gold/30">
                                            <i className="fas fa-pen mr-2"></i> SHOPPING LIST
                                        </button>
                                    )}

                                    <button 
                                        onClick={(e) => {
                                            e.stopPropagation();
                                            window.open(`https://www.google.com/maps/search/?api=1&query=${event.location}`, '_blank');
                                        }}
                                        className="w-full bg-starlux-gold text-starlux-dark py-2 rounded text-xs font-bold tracking-wider flex items-center justify-center gap-2 hover:bg-starlux-accent transition-colors"
                                    >
                                        <span>NAVIGATE</span>
                                        <i className="fas fa-location-arrow"></i>
                                    </button>
                                </div>
                            )}
                        </div>
                    </div>
                </div>
            );
        };

        const BudgetView = () => {
            const budget = 140000;
            const [expenses, setExpenses] = useState([]);
            const [input, setInput] = useState({ item: '', cost: '' });
            
            const total = expenses.reduce((acc, cur) => acc + cur.cost, 0);
            const remaining = budget - total;
            const percent = (remaining / budget) * 100;

            const addExpense = () => {
                if(input.item && input.cost) {
                    setExpenses([{id: Date.now(), ...input, cost: parseInt(input.cost)}, ...expenses]);
                    setInput({item: '', cost: ''});
                }
            };

            return (
                <div className="px-6 animate-fade-up">
                    {/* Card */}
                    <div className="bg-gradient-to-br from-[#4A3B2F] to-[#2B231D] rounded-2xl p-6 border border-starlux-gold/20 shadow-2xl relative overflow-hidden mb-8">
                        <div className="absolute -right-10 -top-10 w-40 h-40 bg-starlux-gold/10 rounded-full blur-3xl"></div>
                        <p className="text-starlux-sub text-xs tracking-widest uppercase mb-1">Budget Balance</p>
                        <h2 className="text-4xl font-serif text-white mb-4">¥ {remaining.toLocaleString()}</h2>
                        <div className="h-1.5 bg-black/30 rounded-full overflow-hidden">
                            <div className="h-full bg-starlux-gold transition-all duration-1000" style={{width: `${percent}%`}}></div>
                        </div>
                        <div className="flex justify-between mt-2 text-xs text-starlux-sub">
                            <span>Used: ¥{total.toLocaleString()}</span>
                            <span>Total: ¥{budget.toLocaleString()}</span>
                        </div>
                    </div>

                    {/* Input */}
                    <div className="flex gap-3 mb-6">
                        <input 
                            value={input.item}
                            onChange={e => setInput({...input, item: e.target.value})}
                            placeholder="Item"
                            className="bg-starlux-card border border-white/10 rounded-lg px-4 py-3 text-white text-sm w-full outline-none focus:border-starlux-gold"
                        />
                        <input 
                            type="number"
                            value={input.cost}
                            onChange={e => setInput({...input, cost: e.target.value})}
                            placeholder="¥"
                            className="bg-starlux-card border border-white/10 rounded-lg px-4 py-3 text-white text-sm w-24 outline-none focus:border-starlux-gold"
                        />
                        <button onClick={addExpense} className="bg-starlux-gold text-starlux-dark w-12 rounded-lg flex items-center justify-center">
                            <i className="fas fa-plus"></i>
                        </button>
                    </div>

                    {/* List */}
                    <div className="space-y-3">
                        {expenses.map(e => (
                            <div key={e.id} className="glass p-4 rounded-xl flex justify-between items-center animate-fade-up">
                                <span className="text-white">{e.item}</span>
                                <span className="text-starlux-accent font-bold">¥ {e.cost.toLocaleString()}</span>
                            </div>
                        ))}
                    </div>
                </div>
            );
        };

        const TranslateView = () => (
            <div className="px-6 grid gap-4 animate-fade-up">
                {phrases.map((p, i) => (
                    <div key={i} className="glass p-6 rounded-2xl border-l-4 border-starlux-gold">
                        <p className="text-xs text-starlux-sub mb-2">{p.cn}</p>
                        <h3 className="text-xl font-bold text-white tracking-wide">{p.jp}</h3>
                    </div>
                ))}
            </div>
        );
        
        // AI Chat Widget
        const AIChatWidget = () => {
            const [isOpen, setIsOpen] = useState(false);
            const [messages, setMessages] = useState([
                { text: "您好！我是您的 2026 福岡・日田之旅專屬 AI 管家。\n我可以幫您查詢行程細節、提供即時日語翻譯，或建議雨天備案。請隨時吩咐！", isUser: false }
            ]);
            const [input, setInput] = useState("");
            const [loading, setLoading] = useState(false);
            const scrollRef = useRef(null);

            useEffect(() => {
                if(scrollRef.current) scrollRef.current.scrollTop = scrollRef.current.scrollHeight;
            }, [messages, isOpen]);

            const handleSend = () => {
                if (!input.trim()) return;
                const userMsg = { text: input, isUser: true };
                setMessages(prev => [...prev, userMsg]);
                setInput("");
                setLoading(true);

                // Simulation for offline use
                setTimeout(() => {
                    let reply = "這是 AI 管家模擬回應：您的行程非常完美！";
                    if (input.includes("雨")) reply = "若遇下雨，Day 1 可以去川端通商店街(有遮雨棚)，Day 3 可改逛天神地下街，Day 4 巨人博物館是室內的，不受影響。";
                    if (input.includes("吃") || input.includes("餐廳")) reply = "推薦您一定要試試博多華味鳥的水炊雞，膠原蛋白豐富！不吃海鮮的話，日田炒麵也是絕佳選擇。";
                    if (input.includes("日語") || input.includes("翻譯")) reply = "不用客氣！「請給我菜單」的日文是：Menu o kudasai (メニューをください)。";
                    
                    setMessages(prev => [...prev, { text: reply, isUser: false }]);
                    setLoading(false);
                }, 800);
            };

            if (!isOpen) {
                return (
                    <button 
                        onClick={() => setIsOpen(true)} 
                        className="fixed bottom-8 right-8 w-14 h-14 bg-starlux-gold text-starlux-dark rounded-full shadow-2xl flex items-center justify-center text-2xl z-50 hover:scale-110 transition-transform"
                    >
                        <i className="fas fa-robot"></i>
                    </button>
                );
            }

            return (
                <div className="fixed bottom-24 right-4 left-4 md:left-auto md:w-80 h-96 bg-[#2B2825] border border-starlux-gold/30 rounded-2xl shadow-2xl z-50 flex flex-col overflow-hidden animate-fade-up">
                    {/* Header */}
                    <div className="bg-starlux-card p-4 flex justify-between items-center border-b border-white/10">
                        <div className="flex items-center gap-2">
                            <i className="fas fa-sparkles text-starlux-gold"></i>
                            <span className="font-serif font-bold text-white">AI Concierge</span>
                        </div>
                        <button onClick={() => setIsOpen(false)} className="text-starlux-sub hover:text-white"><i className="fas fa-times"></i></button>
                    </div>
                    
                    {/* Chat Area */}
                    <div ref={scrollRef} className="flex-1 overflow-y-auto p-4 space-y-4">
                        {messages.map((msg, i) => (
                            <div key={i} className={`flex ${msg.isUser ? 'justify-end' : 'justify-start'}`}>
                                <div className={`max-w-[85%] p-3 rounded-2xl text-sm ${
                                    msg.isUser 
                                    ? 'bg-starlux-gold text-starlux-dark rounded-tr-none' 
                                    : 'bg-white/10 text-white rounded-tl-none border border-white/5'
                                }`}>
                                    <p className="whitespace-pre-line">{msg.text}</p>
                                </div>
                            </div>
                        ))}
                        {loading && (
                            <div className="flex justify-start">
                                <div className="bg-white/10 p-3 rounded-2xl rounded-tl-none flex gap-1 items-center h-8">
                                    <div className="w-1.5 h-1.5 bg-starlux-sub rounded-full typing-dot"></div>
                                    <div className="w-1.5 h-1.5 bg-starlux-sub rounded-full typing-dot"></div>
                                    <div className="w-1.5 h-1.5 bg-starlux-sub rounded-full typing-dot"></div>
                                </div>
                            </div>
                        )}
                    </div>
                    
                    {/* Input */}
                    <div className="p-3 bg-starlux-card border-t border-white/10 flex gap-2">
                        <input 
                            value={input}
                            onChange={(e) => setInput(e.target.value)}
                            onKeyPress={(e) => e.key === 'Enter' && handleSend()}
                            placeholder="Ask me anything..." 
                            className="flex-1 bg-black/20 border border-white/10 rounded-full px-4 py-2 text-sm text-white focus:border-starlux-gold outline-none"
                        />
                        <button onClick={handleSend} className="w-9 h-9 bg-starlux-gold rounded-full flex items-center justify-center text-starlux-dark hover:bg-starlux-accent">
                            <i className="fas fa-paper-plane text-xs"></i>
                        </button>
                    </div>
                </div>
            );
        };

        // --- Main App ---
        const App = () => {
            const [activeTab, setActiveTab] = useState('itinerary');
            const [selectedDay, setSelectedDay] = useState(1);
            const currentData = tripData.days.find(d => d.id === selectedDay);

            return (
                <div className="min-h-screen pb-safe">
                    <NavHeader activeTab={activeTab} setActiveTab={setActiveTab} />
                    
                    <main className="pb-10">
                        {activeTab === 'itinerary' && (
                            <>
                                <DateSelector days={tripData.days} selectedDay={selectedDay} setSelectedDay={setSelectedDay} />
                                
                                <div key={selectedDay} className="animate-fade-up">
                                    <div className="px-6 my-6">
                                        <h2 className="text-2xl font-serif text-white">{currentData.title}</h2>
                                        <p className="text-starlux-gold text-sm mt-1">{currentData.subtitle}</p>
                                    </div>
                                    
                                    <WeatherCard weather={currentData.weather} />
                                    
                                    <div className="px-6 mt-8">
                                        {currentData.events.map((event, i) => (
                                            <TimelineItem 
                                                key={i} 
                                                event={event} 
                                                isLast={i === currentData.events.length - 1} 
                                            />
                                        ))}
                                    </div>
                                </div>
                            </>
                        )}

                        {activeTab === 'wallet' && <BudgetView />}
                        {activeTab === 'translate' && <TranslateView />}
                    </main>
                    
                    <AIChatWidget />
                </div>
            );
        };

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>
