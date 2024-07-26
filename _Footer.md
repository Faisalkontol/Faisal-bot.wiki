ev.on({ 
        cmd: ['dalle3'],
        listmenu: ['dalle3'],
        tag: 'ai',
        energy: 10
    }, async() => {
    let [text1, text2] = cht.q ? cht.q.split("|") : []
     if (!text1) return cht.reply(`*Harap beri deskripsi gambarnya!*`)
        await cht.edit("Bntr...", keys[sender])
        await Exp.sendMessage(cht.id, { image: { url: api.xterm.url + "/api/text2img/dalle3?prompt="+text1 + "&key=" + api.xterm.key + ( text2 ? "&prompt="+text2 : "") } }, { quoted: cht })
	})